# Research: sources/linux/arch/m68k/math-emu/fp_decode.h

## Purpose
This header is the macro-based instruction decoder for the m68k floating-point emulator. It encapsulates effective-address parsing, opcode field extraction, and operand fetch/store scaffolding used by the assembly front-end.

## Important APIs/Data Structures
The file defines decoder-control pseudo-variables (`do_fmovem`, `do_fmovem_cr`, `do_no_pc_mode`, `do_fscc`) and a large macro set including `fp_decode_cond_instr_type`, `fp_decode_move_instr_type`, `fp_decode_sourcespec`, `fp_decode_dest_format`, `fp_decode_src_reg`, `fp_decode_addr_mode`, `fp_decode_addr_reg`, and many address-mode handlers such as `fp_mode_addr_indirect`, `fp_mode_addr_indirect_postinc`, and extension-word decoders. It also documents the calling convention for registers `d0`, `d1`, `d2`, `a0`, `a1`, and `a2` during decoding.

## Control Flow
There is no standalone runtime entry point, but the macros inject a lot of control flow into consumers. They extract opcode fields with `bfextu`, branch through local jump tables, fetch additional instruction words when needed, resolve base/index/displacement forms, and update address registers for postincrement/predecrement or `fmovem` transfers. The controlling pseudo-variables let the same macro bodies adapt to plain arithmetic, conditional instructions, and register-list moves.

## Dependencies
Dependencies are the register get/put helpers from `fp_entry.S`, the instruction-fetch and user-access helpers expected to exist in consumers, and the precise opcode layout of m68k floating-point instructions.

## Integration Points
`fp_scan.S`, `fp_move.S`, `fp_movem.S`, and `fp_cond.S` all include this header and build most of their decode path out of these macros. It is therefore the shared front-end grammar for the whole software FPU.

## Risks
This header is a major single point of failure. Because it uses local labels, pseudo-variables, and injected jump tables, small edits can break multiple consumers in subtle ways. The comments explicitly admit that not every disallowed addressing mode is rejected, so correctness depends partly on upstream instruction streams being well-formed.

## Test/Build Signals
Build signal: all assembly front-end files expand and assemble successfully with the shared macros. Runtime signals are broad: effective-address correctness, register update correctness, and fault-free instruction scanning across the entire FPU emulator.
