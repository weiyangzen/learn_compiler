# Research: sources/linux/arch/sparc/lib/csum_copy_from_user.S

## Purpose
This file is a thin macro wrapper that instantiates a CPU-specific copy engine for copying from user memory. It does not implement its own loop body; it customizes `csum_copy.S` (or the local engine include) with user-space load/store and fault semantics.

## Important APIs/Data Structures
- Primary instantiated symbol: `csum_and_copy_from_user`
- Macro contract: `FUNC_NAME`, `LOAD` or `STORE`, `EX_LD`/`EX_ST`, and often `EX_LD_FP`/`EX_ST_FP` to build `__ex_table` entries.
- User-access mode guard: many variants define `PREAMBLE` that checks `%asi` against `ASI_AIUS` and falls back to `raw_copy_in_user` when the caller is not using the expected user ASI.

## Control Flow
The top of the file defines faulting access macros and the return convention, then `#include`s the shared copy core. The included engine expands into the real function body, so the effective control flow is: optional `%asi` validation, size/alignment dispatch in the shared core, and exception-table based early return on user access faults.

## Dependencies
Dependencies are the included copy core (`csum_copy.S`), the SPARC `%asi` user-access convention, and the exception-table ABI used by the kernel fault handler. Build-visible context: `lib-$(CONFIG_SPARC64) += csum_copy.o csum_copy_from_user.o csum_copy_to_user.o`

## Integration Points
These wrappers are the architecture-level `copy_{from,to}_user` backends selected by runtime patching or by direct symbol binding. They integrate with the raw user-copy API and with the CPU-family patch files in the same directory.

## Risks
The wrapper is small but fragile: its macro names must match the labels expected by the included core, and the fixup return values must stay consistent with the kernel convention for 'bytes not copied' versus plain success.

## Test/Build Signals
The source is 22 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are fault fixups, ASI-aware memory access. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
