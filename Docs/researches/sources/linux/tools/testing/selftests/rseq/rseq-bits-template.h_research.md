# Research: sources/linux/tools/testing/selftests/rseq/rseq-bits-template.h

## Purpose
This header parameterizes architecture-specific rseq primitive definitions so the same bits header can emit CPU-ID, MM-CID, and CPU-ID-independent variants with relaxed or release memory ordering suffixes.

## Important APIs/Data Structures
It defines `RSEQ_TEMPLATE_CPU_ID_OFFSET`, `RSEQ_TEMPLATE_CPU_ID_FIELD`, `RSEQ_TEMPLATE_SUFFIX`, and `RSEQ_TEMPLATE_IDENTIFIER(x)`. The suffixes include forms such as `_relaxed_cpu_id`, `_release_cpu_id`, `_relaxed_mm_cid`, `_release_mm_cid`, and `_relaxed`.

## Control Flow
Preprocessor branches require one of `RSEQ_TEMPLATE_CPU_ID`, `RSEQ_TEMPLATE_MM_CID`, or `RSEQ_TEMPLATE_CPU_ID_NONE`, plus a memory-order selector. Invalid direct inclusion triggers `#error`.

## Dependencies
The header depends on offset macros such as `RSEQ_CPU_ID_OFFSET` and `RSEQ_MM_CID_OFFSET`, token concatenation from `compiler.h`, and the surrounding architecture header setting the template macros before including a bits file.

## Integration Points
Every `rseq-ARCH.h` file includes its corresponding `rseq-ARCH-bits.h` multiple times under different template macro combinations. The generated identifiers become the concrete primitive functions used by `rseq.h` wrappers and tests.

## Risks
Macro leakage would generate wrong names or wrong ABI fields, so `rseq-bits-reset.h` must clean up after each inclusion path. Direct inclusion is intentionally rejected because the header has no sensible standalone meaning.

## Test/Build Signals
Build success across all architecture headers is the main signal. Runtime validation is indirect through CPU-ID and MM-CID rseq tests using the generated variants.
