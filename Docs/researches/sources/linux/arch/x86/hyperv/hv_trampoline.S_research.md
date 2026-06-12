# Research: sources/linux/arch/x86/hyperv/hv_trampoline.S

## Purpose
This assembly file is the protected-mode to long-mode trampoline used by Hyper-V root crash devirtualization. Hyper-V returns here after `HVCALL_DISABLE_HYP_EX`.

## Important APIs/Data Structures
- `hv_crash_asm32` is the 32-bit protected-mode entry point the hypervisor jumps to.
- `hv_crash_asm64` is the long-mode continuation that restores the kernel CR3 and jumps to the C entry point.
- The file consumes a packed `hv_crash_tramp_data` layout via hard-coded offsets such as `HV_CRASHDATA_OFFS_TRAMPCR3` and `HV_CRASHDATA_OFFS_C_entry`.

## Control Flow
- The 32-bit stub enables PAE, loads the temporary trampoline CR3, sets `EFER.LME`, enables paging, loads a temporary GDT, and far-jumps into the 64-bit code segment.
- The 64-bit stub restores the real kernel CR3 and jumps to the saved C continuation address.
- `hv_crash_asm_end` marks the copied-code extent used by the C-side setup code.

## Dependencies
- Depends on offset constants matching the C struct layout built in `hv_crash.c`.
- Uses x86 control-register and MSR definitions plus alternative/ENDBR support macros.

## Integration Points
- Copied into a low-4G page by `hv_crash_trampoline_setup()` in `hv_crash.c`.
- Forms the assembly half of the root crash/kdump devirtualization path.

## Risks
- Any offset mismatch with `hv_crash.c` breaks crash recovery completely.
- This code cannot rely on normal kernel relocations or stack conventions, so even small instrumentation or calling-convention changes are dangerous.

## Test/Build Signals
- Correct build requires the special crash-object flags from the Makefile.
- Runtime validation only appears in crash/devirtualization scenarios, where it must successfully restore long mode and reach `hv_crash_c_entry()`.
