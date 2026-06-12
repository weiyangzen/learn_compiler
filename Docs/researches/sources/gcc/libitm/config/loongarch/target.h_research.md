# Research: sources/gcc/libitm/config/loongarch/target.h

## Purpose
Declares the LoongArch `gtm_jmpbuf` and target helper constants needed by generic libitm code. It is the C/C++ companion to the LoongArch assembly save/restore implementation.

## Important APIs/Data Structures
`gtm_jmpbuf` stores frame pointer, return address, CFA, nine saved GPRs, and optional saved FPR arrays sized according to single- or double-float ABIs. The header also defines `HW_CACHELINE_SIZE` as `128` and a compiler-barrier `cpu_relax()`.

## Control Flow
There is no runtime control flow beyond the inline relax helper. Conditional compilation selects whether the FPR array is present and which scalar type it uses.

## Dependencies
Must match `config/loongarch/sjlj.S` exactly. Generic runtime code also depends on `jb.cfa` and the cache-line constant.

## Integration Points
This header supplies the saved-context contract for LoongArch transactional aborts and feeds alignment logic elsewhere in the runtime. It also determines how generic stack-masking code interprets the jump buffer.

## Risks
The structure varies with the floating-point ABI, so mismatched compile flags between C and assembly would be fatal. The fixed cache-line size is a tuning assumption rather than a runtime query.

## Test/Build Signals
Cross-builds for supported LoongArch ABI combinations are the main build signal. Abort-path tests validate the structure/assembly contract.
