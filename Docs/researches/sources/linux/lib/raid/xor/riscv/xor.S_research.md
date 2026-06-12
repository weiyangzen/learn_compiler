# Research: sources/linux/lib/raid/xor/riscv/xor.S

## Purpose

Implements RISC-V Vector XOR kernels for destination plus one to four source buffers.

## Important APIs and Data Structures

- Exports `xor_regs_2_`, `xor_regs_3_`, `xor_regs_4_`, and `xor_regs_5_` with `SYM_FUNC_START/END`.
- Uses `vsetvli`, `vle8.v`, `vxor.vv`, and `vse8.v`.

## Control Flow

- Each function chooses a vector length for the remaining bytes, loads destination and source vectors, XORs the selected sources, stores the result, advances pointers, subtracts processed bytes, and loops until done.
- The routines are byte-oriented, so they adapt to hardware vector length.

## Dependencies

- Depends on Linux assembly linkage headers and RISC-V vector ISA support.
- Called only through `xor-glue.c` under `kernel_vector_begin/end()`.

## Integration Points

- Provides the raw compute engine for `xor_block_rvv`.
- Integrates with C prototypes exposed by architecture assembly headers.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Incorrect pointer register use would corrupt source or destination buffers.
- The assembly must remain synchronized with the C low-level handler calling convention.

## Test and Build Signals

- Build signal is assembler support for vector mnemonics under `CONFIG_RISCV_ISA_V`.
- Runtime signal is `xor_kunit` passing across varied lengths and source counts.
