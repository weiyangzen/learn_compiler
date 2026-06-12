# Research: sources/linux/lib/raid/xor/loongarch/xor_simd.c

## Purpose

Instantiates LoongArch LSX and LASX cache-line XOR kernels from a common template.

## Important APIs and Data Structures

- Defines LSX macros around `vld`, `vst`, and `vxor.v`.
- Defines LASX macros around `xvld`, `xvst`, and `xvxor.v`.
- Includes `xor_template.c` twice to generate `__xor_lsx_*` and `__xor_lasx_*`.

## Control Flow

- Each generated function processes one 64-byte line per loop.
- It loads the destination vectors, loads each source line into temporary vector registers, XORs into the destination registers, stores the destination line, and advances pointers.

## Dependencies

- Depends on `xor_simd.h` for exported function prototypes.
- Relies on `CONFIG_CPU_HAS_LSX` and `CONFIG_CPU_HAS_LASX` to gate emitted instruction sets.

## Integration Points

- Called by `xor_simd_glue.c`, which wraps the functions with `kernel_fpu_begin/end()`.
- Provides the architecture-specific kernels behind `xor_block_lsx` and `xor_block_lasx`.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- Executing these functions outside the FPU section can corrupt user/vector state.
- Template macro definitions must fully match `xor_template.c` expectations.

## Test and Build Signals

- Build signal is assembler acceptance of LSX/LASX mnemonics.
- Runtime signal is KUnit parity correctness with LSX/LASX selected or benchmarked.
