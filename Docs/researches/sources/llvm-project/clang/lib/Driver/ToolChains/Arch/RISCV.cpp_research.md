# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/RISCV.cpp

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/RISCV.cpp`
Purpose: implements RISC-V architecture-string, ABI, CPU, and feature derivation, with special handling for `native`, Android/Fuchsia defaults, and strict/unaligned access policy. Important symbols: local `getArchFeatures` and `isValidRISCVCPU`, plus `getRISCVTargetFeatures`, `getRISCVABI`, `getRISCVArch`, and `getRISCVTargetCPU`; dependencies are `RISCVISAInfo`, `RISCVTargetParser`, host CPU/features, and common feature-group handling. Integration role: this is the main bridge from `-march/-mcpu/-mabi` to a parsed ISA feature set, plus postprocessing for relax and unaligned memory behavior. Risks/study notes: defaults intentionally deviate from GCC in some bare-metal and OS-specific cases; ABI defaulting ignores parse errors and falls back to triple logic; `native` on generic hosts may synthesize an ISA string from probed features instead of a named CPU.
