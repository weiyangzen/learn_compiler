# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_arm64.cpp

## Purpose
Implements ARM64 POSIX core-file register access, including optional Linux ARM64 register sets such as SVE, streaming SVE, pointer authentication, TLS, ZA/SME, MTE, ZT, FPMR, GCS, and POE.

## Important APIs and Data Structures
Important APIs are `Create`, the constructor, `ConfigureRegisterContext`, `CalculateSVEOffset`, `GetSVEBuffer`, `ReadRegister`, and read/write stubs. Data includes `m_gpr_data`, `m_fpr_data`, optional note extractors for each extended regset, `m_sve_state`, `m_sve_vector_length`, `m_sme_pseudo_regs`, and `m_register_flags_detector`.

## Control flow
`Create` scans notes with `getRegset` to build an optional register-set mask before constructing `RegisterInfoPOSIX_arm64`. The constructor detects register-flag fields from AUXV HWCAP values, stores note extractors, and configures vector lengths and SME pseudo registers. `ReadRegister` first serves GPRs from `m_gpr_data`, then routes FPR/SVE/PAuth/TLS/MTE/GCS/SME/FPMR/POE reads to the corresponding note data with architecture-specific offset logic. Writes and stepping are disabled for core dumps.

## Dependencies
This file depends on ARM64 process utility register metadata, SVE ptrace definitions, AUXV parsing, register flag detection, `ProcessElfCore`, `RegisterUtilities`, LLDB thread/register utilities, and LLVM triples.

## Integration points
It is used for ARM64 ELF core threads. It consumes `ProcessElfCore::GetAuxvData` and note data parsed into `ThreadData.notes`, and it configures dynamic register metadata exposed to LLDB users.

## Risks
Extended register support relies on exact Linux note sizes and offsets; malformed or partial notes can trip assertions in read paths. SVE/SME state handling is complex and vector-length dependent. Some optional features are Linux-specific, while AUXV handling also accounts for FreeBSD HWCAP names. This context is read-only, so write APIs return false.

## Test/Build Signals
Tests should cover ARM64 cores with only GPR/FPR, SVE FPSIMD state, full SVE, streaming SVE, disabled and active ZA, PAuth, TLS, MTE, FPMR, GCS, POE, and malformed/missing optional notes. Build coverage should catch API drift in ARM64 register-info masks.
