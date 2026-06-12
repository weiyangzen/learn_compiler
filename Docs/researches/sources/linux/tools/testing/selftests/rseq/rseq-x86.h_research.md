# Research: sources/linux/tools/testing/selftests/rseq/rseq-x86.h

## Purpose
This x86 header defines rseq signature, TLS segment offsets, memory barriers, table/abort macros, and template expansion for x86 and x86_64 primitives.

## Important APIs/Data Structures
It defines `RSEQ_SIG`, ABI offsets for `cpu_id`, `rseq_cs`, and `mm_cid`, segment selectors (`%fs` on x86_64, `%gs` on i386), barrier helpers, table/abort/cmpfail sections, and CPU/MM-CID comparison macros. It includes `rseq-x86-bits.h` under all template modes.

## Control Flow
Compile-time branches select 64-bit or 32-bit x86 behavior, including segment register and barrier sequences. Runtime control flow lives in generated asm-goto primitives.

## Dependencies
The file depends on x86 TLS segment conventions, common rseq macros, `rseq-x86-bits.h`, and a correct `rseq_offset` from `rseq.c`.

## Integration Points
Selected by `rseq.h` on x86, it is tightly coupled with `rseq-x86-thread-pointer.h` and with `rseq.c`'s TLS offset calculation. It supports offset-deref add through the bits header.

## Risks
Hard-coded ABI offsets must stay aligned with `struct rseq_abi`. Segment-relative addressing makes wrong `rseq_offset` immediately fatal for optimized paths.

## Test/Build Signals
x86 build success validates macro expansion for 32-bit or 64-bit. Runtime success includes broad `param_test.c` coverage and membarrier mode through offset-deref add.
