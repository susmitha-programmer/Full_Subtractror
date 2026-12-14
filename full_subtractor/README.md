Full Subtractor using Verilog HDL

-About the Project

After implementing a Half Subtractor, I moved on to designing a Full Subtractor using Verilog HDL.

A Full Subtractor is a combinational logic circuit that performs binary subtraction using three inputs: A, B and Borrow-in. It produces two outputs: Difference and Borrow-out.

In this project, I wrote the Verilog design, created a testbench and simulated all eight possible input combinations to verify the circuit's functionality.

Inputs:
A -Minuend
B -Subtrahend
Bin-Borrow input

Outputs:
- Difference-Result of subtraction
- Bout- Borrow output

Boolean Expressions:

- Difference = A XOR B XOR Bin
- Bout = (A' AND B) OR (A' AND Bin) OR (B AND Bin)

Truth Table:

| A | B | Bin | Difference | Bout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

Design and Simulation:

The circuit was implemented using Verilog HDL with continuous assignments.

I used a testbench to apply all eight input combinations and observed the output signals using EPWave.

The simulation results matched the expected truth table.

Tools Used:

- EDA Playground
- Visual Studio Code

Project Files:

- `full_subtractor.v` 
- `full_subtractor_tb.v` 
- `waveform.png`

What I Learned:

- Designing a Full Subtractor using Verilog.
- Understanding borrow input and borrow output.
- Writing and running a testbench.
- Verifying combinational logic through waveform simulation.

Result:

Successfully implemented and simulated a 1-bit Full Subtractor. All eight input combinations produced the expected outputs.
