# Research: sources/linux/arch/m68k/math-emu/fp_cond.S

## Purpose
This assembly file emulates the conditional FPU instruction family: floating-point branches (`fbcc`), decrement-and-branch (`fdbcc`), and set-byte-on-condition (`fscc`), along with the condition-code evaluator shared by those paths.

## Important APIs/Data Structures
Exported entry points are `fp_fscc`, `fp_fbccw`, and `fp_fbccl`. The internal workhorse is `fp_compute_cond`, which reads emulated FPSR condition bits from `FPDATA` and returns a boolean in `d0`. The file relies on decode macros from `fp_decode.h` and status-register access macros from `fp_emu.h`.

## Control Flow
`fp_fbccw` and `fp_fbccl` compute branch targets from word or long displacements, call `fp_compute_cond`, and update the emulated PC when the condition is true. `fp_fdbcc` decrements a data register and branches only when the condition is false and the counter has not wrapped. `fp_fscc` first computes the condition value, then decodes a destination effective address and stores either 0x00 or 0xFF through a register or memory path. `fp_compute_cond` optionally marks unordered comparisons when the opcode requests NaN-sensitive behavior, then dispatches through a jump table implementing the 16 standard floating-point condition predicates using the FPSR NAN/Z/N bits.

## Dependencies
Dependencies are the emulated FPU status block `FPDATA`, register access helpers from `fp_entry.S`, addressing-mode decoders from `fp_decode.h`, and user-memory access macros used when writing result bytes.

## Integration Points
`fp_scan.S` sends decoded conditional opcodes into this file. The resulting PC updates, data-register writes, or memory byte stores then flow back through the common `fp_end`/`fp_final` handling in `fp_util.S`.

## Risks
Conditional instruction emulation is sensitive to exact FPSR bit placement and to how unordered comparisons update condition state. Because the file mixes control-flow updates with effective-address decoding and user-memory stores, a bad decode or access fault can redirect into the access-error signal path in `fp_entry.S`. `ftrap`-style modes are explicitly treated as illegal here.

## Test/Build Signals
Build signal: successful assembly of the jump-table-driven condition logic and linkage with decode/helper symbols. Runtime signals would be correct branching and condition-byte writes for ordered, unordered, zero, negative, and NaN cases.
