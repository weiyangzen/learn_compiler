# Research: sources/gcc/libsanitizer/asan/asan_rtl_x86_64.S

## Purpose
`asan_rtl_x86_64.S` provides hand-written x86_64 assembly fast-path access-check helpers for AddressSanitizer. These routines let compiler instrumentation validate memory accesses using the accessed address already held in a specific register, avoiding generic call setup overhead.

## Important APIs/data structures
- Macro families generate per-register, per-operation, per-size check routines:
  - `FNAME(reg, op, s, i)` yields symbols like `__asan_check_RAX_load_1_add`.
  - `ASAN_MEMORY_ACCESS_CALLBACK_ADD_{1,2,4,8,16}` instantiate fixed-size helpers.
- Shadow access helpers:
  - `ASAN_MEMORY_ACCESS_INITIAL_CHECK_ADD`
  - `ASAN_MEMORY_ACCESS_EXTRA_CHECK_{1,2,4}`
  - `ASAN_MEMORY_ACCESS_CHECK_ADD`
  - `ASAN_MEMORY_ACCESS_FAIL`
- Failure paths jump to `__asan_report_*_asm` wrappers rather than returning error codes.

## Control flow
Each generated function receives the checked address in a fixed register such as `RAX`, `RBX`, or `R12`. The helper converts the address to a shadow address by shifting right three bits and adding `ASAN_SHADOW_OFFSET_CONST`. For 1-, 2-, and 4-byte accesses, it loads the shadow byte and, if non-zero, performs an extra intra-granule bounds test using the low three address bits plus access width minus one. For 8- and 16-byte accesses, a non-zero shadow byte/word immediately implies failure, so no extra partial-granule math is needed. Success returns directly; failure moves the original address into `%rdi` and jumps to the corresponding `_asm` report routine.

The file instantiates helpers for all general-purpose registers except `R10` and `R11`, because those registers are reserved by the calling/instrumentation convention noted in the file comment.

## Dependencies
- `asan_mapping.h` for `ASAN_SHADOW_OFFSET_CONST`.
- `sanitizer_common/sanitizer_asm.h` for assembler helper macros such as `ASM_TYPE_FUNCTION` and `NO_EXEC_STACK_DIRECTIVE`.
- Runtime report wrappers `__asan_report_load*_asm` and `__asan_report_store*_asm`, supplied by `asan_rtl_static.cpp` or equivalent runtime objects.

## Integration points
- Compiler-generated instrumentation can select a helper matching the register that already contains the address, which reduces register shuffling and call overhead.
- The file is tightly coupled to ASan shadow mapping constants and to the report wrapper ABI.
- It is also coupled to the PLTSafe code-generation policy mentioned in the comment, which guarantees `R10`/`R11` are not needed as callback targets.

## Risks
- Any change in shadow mapping formula or shadow granularity requires mirrored assembly updates.
- The per-register symbol matrix is large and macro-generated; subtle naming or ABI drift can break a subset of instrumentation patterns without obvious compile-time diagnostics.
- The direct jumps to `_asm` report wrappers assume those wrappers preserve expected calling convention semantics.

## Test/build signals
- The `#if defined(__x86_64__)` guard shows the file is architecture-specific and should only assemble on x86_64 targets.
- Successful assembly and linkage against `_asm` report symbols is the primary build signal.
- Runtime validation should exercise fixed-size load/store checks across multiple operand registers to confirm the generated symbol family matches compiler instrumentation expectations.
