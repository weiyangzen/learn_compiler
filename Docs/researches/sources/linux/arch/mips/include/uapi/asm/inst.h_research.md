# Research: sources/linux/arch/mips/include/uapi/asm/inst.h

## Purpose
Provides the canonical userspace-visible description of MIPS instruction encodings, including opcode enums and packed format structs. It is the decoding vocabulary shared by debuggers, emulators, tracers, probes, and some kernel instrumentation code.

## Important APIs/Data Structures
Key structs: `struct j_format`, `struct i_format`, `struct u_format`, `struct c_format`, `struct r_format`, `struct c0r_format`, `struct mfmc0_format`, `struct co_format`, `struct p_format`, `struct f_format`. Key enums: `enum major_op`, `enum spec_op`, `enum spec2_op`, `enum spec3_op`, `enum mult_op`, `enum multu_op`, `enum div_op`, `enum divu_op`, `enum dmult_op`, `enum dmultu_op`. Prominent macros/constants: `MM_NOP16`.

## Control Flow
The file is declarative but structurally rich: enums partition the opcode space (`major_op`, `spec_op`, `cop_op`, and many others), while format structs describe how to interpret instruction words. Consumers drive runtime decode logic from these tables and bitfield layouts.

## Dependencies
Direct dependencies: `asm/bitfield.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Directly used by ptrace-like tooling, uprobes, instruction emulators, and any code that needs architecture-accurate decode metadata. Depends on `bitfield.h` for endian-safe field layout.

## Risks
Very high ABI and tooling sensitivity. A single wrong opcode or field definition poisons disassembly, probe relocation, and emulation across many consumers.

## Test/Build Signals
The header is comparatively large at about 1174 lines, which usually means broad config and ABI coverage rather than a single narrow helper. The file is mostly declarative and is centered on exported types rather than callable code paths.
