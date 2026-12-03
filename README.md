# -Text-additier-app-
Text editor app
# Import tkinter for creating GUI
import tkinter as tk
from tkinter import filedialog, messagebox

# Main window code
root = tk.Tk()
root.title("Simple Text Editor")
root.geometry("800x600")

# Create text area
text = tk.Text(
	root,
	wrap=tk.WORD,
	font=("Helvetica", 12))


text.pack(expand=True, fill=tk.BOTH)

# Main logic starts now

# Function 1 - to create a new file
def new_file():
    text.delete(1.0, tk.END)
	
# Function 2 - to open a new file 

	# open seleceted file
   
def open_file():
    file_path = filedialog.askopenfilename(
        defaultextension=".txt",
        filetypes=[("Text Files", "*.txt")]
    )
# open seleceted file
    if file_path:
        with open(file_path, "r") as file:
            text.delete(1.0, tk.END)
            text.insert(tk.END, file.read())



# Function 3 - to open a new file 	

def save_file():
	# open save file filedialog
	file_patn= filedialog.asksaveasfilename(
		defaultextensins=".txt",
		filetypes =[("text files","*.txt")]
  )

	if file_path: 
		with open(file_path,"w") as file:
			file.write(text(1.0, tk.END))


messagebox.showinfo(" info","file saved successfully")
		
# crate menu bar 
menu= tk.mena(root)
root.config(menu=menu)
file_menu= tk.menu(menu)


# new, open file, save, exit

# add file menu to menu bar
menu.add_cascade(label="file", menu=file_menu)


file_menu.add_command("new", command=new_file)
file_menu.add_command("open",command= new_file)  
file_menu.add_command("save",command= new_file)
file_menu.add_command("exit",command= new_file)
file_menu.add_separator()  


# Start and keep the window running
root.mainloop()

