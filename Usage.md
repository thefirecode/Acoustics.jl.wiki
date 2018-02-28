The acoustics package is designed to be used in the julia interactive shell and/or embedded inside code. The simplest way is to use the program in the interactive shell.

1.open julia
2. type the command "using Acoustics,LibSndFile" this will make the function of acoustics and LibSndFile visible to the interactive session. LibSndFile handle reading and writing sound files
3. To load a Sound File "varibale name" =load("direction.soundfiletype") e.g. "a=load("acoustic.wav")"
4. the audio file will now be loaded into memory 

notes
julia looks for audio files in your working directory to view what is your current working directory type "pwd()" into the interactive session 
