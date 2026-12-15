SYNCHRONOUS FIFO USING THE VERILOG

About : 
In this project, I designed an 8-bit, 8-depth Synchronous FIFO (First In, First Out) using Verilog HDL.
A FIFO is a memory-based circuit that stores data and follows the First In, First Out principle. The first data written into the FIFO is the first data read from it. Since it is synchronous, both read and write operations are controlled by the same clock signal.

Design Details : 
Data Width: 8 bits
FIFO Depth: 8 locations
Clock: Single clock signal
Reset: Synchronous reset
Write Enable: Controls the write operation
Read Enable: Controls the read operation
Full Flag: Indicates when the FIFO is full
Empty Flag: Indicates when the FIFO is empty

Tools Used : 
Verilog HDL
EDA Playground

Simulation : 
I created a testbench to check the FIFO operations, including writing data, reading data, and checking the full and empty conditions. The simulation helped verify the correct data flow and FIFO functionality.

What I Learned : 
Through this project, I understood how a Synchronous FIFO works and gained practical experience in memory storage, read and write pointers, FIFO status flags, and Verilog testbench development.
