# Research: sources/linux/arch/x86/kernel/acpi/madt_wakeup.c

## Purpose
This file implements ACPI MADT multiprocessor wakeup support on x86, including CPU handoff to firmware, mailbox-based secondary wakeup, and the restrictions that follow from the MADT wake structure version.

## Important APIs/Data Structures
- `acpi_parse_mp_wake()` is the table parser reached from ACPI MADT boot processing.
- `acpi_wakeup_cpu()` is the APIC wake callback installed through `apic_update_callback()`.
- `acpi_mp_setup_reset()` builds the identity mapping and installs `smp_ops.play_dead`, `smp_ops.stop_this_cpu`, and `smp_ops.cpu_die`.
- State is held in `acpi_mp_wake_mailbox_paddr`, `acpi_mp_wake_mailbox`, `acpi_mp_pgd`, and `acpi_mp_reset_vector_paddr`.

## Control Flow
- `acpi_parse_mp_wake()` validates the variable-sized MADT wake entry, caches the mailbox physical address, and checks whether version 1 reset-vector support exists.
- For version 1 entries, `acpi_mp_setup_reset()` allocates a PGD with memblock, identity maps the already-mapped RAM ranges, the reset vector page, and the page containing `asm_acpi_mp_play_dead()`, then installs the new `smp_ops`.
- If reset setup fails, or if only the older MADT wake structure exists, `acpi_mp_disable_offlining()` disables CPU offlining and zeros the mailbox address in the ACPI structure to protect later kexec kernels.
- `acpi_wakeup_cpu()` lazily remaps the mailbox, writes APIC ID and wake vector, uses `smp_store_release()` to publish the wake command, and spins until firmware clears the command.
- `acpi_mp_cpu_die()` uses the mailbox `TEST` command to verify BIOS took ownership before declaring the CPU dead.

## Dependencies
- ACPI MADT wakeup structures, `memblock`, page-table identity mapping helpers, APIC callback plumbing, CPU hotplug controls, and the assembly stub in `madt_playdead.S`.
- The file also references Intel PT and reboot/NMI headers because this path overlaps with deep platform reset and CPU state transitions.

## Integration Points
- `boot.c` calls `acpi_parse_mp_wake()` after successful MADT LAPIC/IOAPIC parsing.
- Secondary CPU bring-up switches from the usual APIC callback to `acpi_wakeup_cpu()` once this file installs it.
- CPU offline flows call back into the installed `smp_ops` methods and eventually into `asm_acpi_mp_play_dead()`.

## Risks
- `acpi_wakeup_cpu()` waits indefinitely for the mailbox command to clear; the file explicitly chooses correctness over timeout in hostile virtualization environments.
- CPU offlining is disabled unless the firmware exposes a version 1 MADT wake structure and reset-vector setup succeeds.
- The identity-mapping setup is fragile: failure to map the reset vector or the play-dead stub leaves the feature unusable.

## Test/Build Signals
- Errors are surfaced through `pr_warn_once()`, `pr_warn()`, and `pr_err()` messages for missing mailbox support, reset-vector setup failure, and failed BIOS handoff.
- `__init` annotations and the one-shot `apic_update_callback()` installation are the main lifecycle signals.
