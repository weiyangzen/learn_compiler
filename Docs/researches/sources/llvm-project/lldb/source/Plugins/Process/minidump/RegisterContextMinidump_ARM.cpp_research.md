# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/RegisterContextMinidump_ARM.cpp

## Purpose
Implements a read-only ARM minidump register context with general-purpose and floating-point/vector register descriptions and raw context decoding.

## Important APIs/data structures
- `RegisterContextMinidump_ARM::Context` contains flags, `r[16]`, `cpsr`, `fpscr`, VFP/NEON registers, and extra fields.
- Static `RegisterInfo` tables describe ARM GPRs, FPSCR, D/S/Q floating-point registers, generic register mappings, DWARF/EH frame mappings, and Apple-vs-non-Apple frame pointer aliases.
- Register sets are `gpr` and `fpu`.
- Public methods expose register counts, register info, register sets, register reads, name lookup, and register-kind conversion.

## Control flow
The constructor sequentially reads little-endian values from a `DataExtractor` into `m_regs`. Register metadata methods return static table entries, substituting `fp` as `r7` on Apple ARM and `r11` elsewhere. `ReadRegister` copies bytes from `m_regs` at the register info offset into a `RegisterValue`. Writes always fail.

## Dependencies
Depends on ARM DWARF and EH-frame register number utilities, LLDB register/value/data utilities, and the header's minidump context definitions.

## Integration points
`ThreadMinidump::CreateRegisterContextForFrame` constructs this class for ARM minidumps, passing an Apple flag based on the target triple vendor. LLDB register display, unwinding, and generic PC/SP/FP/RA access use the register info declared here.

## Risks
The constructor does not appear to validate `context_flags` before reading fields, so absent register groups may still be represented as zero/default data. Floating-point/vector layout must match Breakpad/Crashpad context layout. Apple frame-pointer aliasing is architecture/vendor-sensitive.

## Test/build signals
Built by the minidump plugin. Tests should verify ARM register counts, register-kind mappings, Apple/non-Apple FP aliases, GPR reads, floating-point/vector reads, and write rejection using known ARM minidump context bytes.
