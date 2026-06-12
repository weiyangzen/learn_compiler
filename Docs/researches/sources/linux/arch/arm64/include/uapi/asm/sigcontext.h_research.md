# Research: sources/linux/arch/arm64/include/uapi/asm/sigcontext.h

## Purpose
- Defines the ARM64 signal-frame ABI, including the base `sigcontext` and extensible context records for FPSIMD, ESR, SVE, SME, PAC-adjacent state, POE, GCS, and future records.

## Important APIs/data structures
- `struct sigcontext` holds fault address, general registers, and a reserved area for extension records.
- `struct _aarch64_ctx` is the record header used by `fpsimd_context`, `esr_context`, `extra_context`, `sve_context`, `za_context`, `zt_context`, `gcs_context`, and others.
- Macro families such as `SVE_SIG_*`, `ZA_SIG_*`, and `ZT_SIG_*` compute variable-size record layouts from vector-length metadata.

## Control flow
- Signal delivery builds a stack frame whose reserved area starts with one or more typed records and ends with a null terminator record; signal return consumers walk the same structure and may need to resize optional records.
- The comments define strict placement rules for `extra_context` and which records must stay inside `sigcontext.__reserved[]` versus extra space.

## Dependencies
- Depends on Linux types and on the low-level SVE sizing header `asm/sve_context.h`.

## Integration points
- Core user-space ABI for signal handlers, unwinders, checkpoint or restore tools, debuggers, and crash dump readers on ARM64.

## Risks
- The record protocol is extensible but tightly constrained; layout changes can break old user-space parsers or signal-return logic.
- Variable-length SVE and ZA state makes size computations nontrivial, especially when switching streaming mode or vector length across signal boundaries.

## Test/build signals
- Header consumers include libc and debuggers; runtime validation typically comes from signal selftests and core-dump interoperability.
