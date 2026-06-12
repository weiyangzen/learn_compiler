# Research: sources/linux/arch/x86/kernel/acpi/madt_playdead.S

## Purpose
This assembly stub hands a CPU from Linux back to firmware during ACPI MADT multiprocessor wake/offline flows.

## Important APIs/Data Structures
- The only symbol is `asm_acpi_mp_play_dead`.
- Calling convention is documented in-file: `%rdi` carries the reset vector address and `%rsi` carries the identity-mapped PGD.

## Control Flow
- Clear `CR4.PGE` so the upcoming `CR3` switch flushes global TLB entries.
- Load the identity mapping into `CR3`.
- Jump directly to the firmware reset vector.

## Dependencies
- `madt_wakeup.c` prepares the reset vector and identity page tables and installs callers into `smp_ops`.
- The file depends on x86 control-register semantics and the exact address identity guarantees built by `acpi_mp_setup_reset()`.

## Integration Points
- `acpi_mp_stop_this_cpu()` and `acpi_mp_play_dead()` in `madt_wakeup.c` call this stub.
- The identity mapping must contain this code at the same virtual location before and after the `CR3` switch.

## Risks
- Any mismatch between the kernel mapping and the identity mapping will crash immediately after the `CR3` write.
- This path intentionally leaves normal kernel control flow and gives execution to firmware, so debugging after the jump is limited.

## Test/Build Signals
- The file includes speculation annotations (`ANNOTATE_NOENDBR`, `ANNOTATE_RETPOLINE_SAFE`) and is page-aligned.
- There is no selftest here; correctness is indirectly signaled by successful CPU offline/handover in MADT wakeup paths.
