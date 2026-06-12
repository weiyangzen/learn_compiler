# Research: sources/linux/arch/x86/kernel/acpi/sleep.c

## Purpose
This file is the x86 low-level ACPI sleep bridge. It prepares real-mode and protected-mode resume metadata, exposes the firmware wakeup address, and hands control to architecture-specific suspend assembly.

## Important APIs/Data Structures
- `acpi_get_wakeup_address()` exports the physical wakeup trampoline entry.
- `x86_acpi_enter_sleep_state()` is the C wrapper that assembly calls to invoke `acpi_enter_sleep_state()`.
- `x86_acpi_suspend_lowlevel()` is the core routine that validates and fills `struct wakeup_header`.
- Global state includes `acpi_realmode_flags` and, on 64-bit SMP, the temporary `temp_stack`.

## Control Flow
- `x86_acpi_suspend_lowlevel()` first resolves the low-memory `wakeup_header` through `real_mode_header` and rejects mismatched signatures.
- It then saves video mode and key machine state into the header: CR0, optional CR4, optional MSRs, real-mode flags, magic values, and on 32-bit the resume GDT/EFER/CR3 entry information.
- On 64-bit SMP, it temporarily rewires `current->thread.sp` to `temp_stack` and may seed `smpboot_control` so the resuming CPU can identify itself before the full context restore.
- The routine sets either `header->pmode_entry`/`saved_magic` for 32-bit or `initial_code`/`saved_magic` for 64-bit, then pauses function-graph tracing, calls `do_suspend_lowlevel()`, and resumes tracing on return.
- `acpi_sleep_setup()` parses the `acpi_sleep=` command line for S3/S4/NVS ordering flags, and `init_s4_sigcheck()` enables ACPI S4 hardware-signature checking by default for guests.

## Dependencies
- Real-mode wakeup structures from `../../realmode/rm/wakeup.h`.
- Assembly entry points and globals declared in `sleep.h`, including `wakeup_pmode_return`, `wakeup_long64`, and `do_suspend_lowlevel`.
- CPU register/MSR helpers, hypervisor detection, and ftrace graph-tracing controls.

## Integration Points
- Generic ACPI sleep code reaches this file through the suspend low-level callback seeded in `boot.c`.
- The 32-bit and 64-bit wakeup assembly files consume the header fields and magic values initialized here.
- Hypervisor behavior matters for S4 signature checking and for SMP resume behavior.

## Risks
- The resume path is tightly coupled to exact wakeup-header layout and magic constants; corruption here usually becomes a resume-time hang.
- The 64-bit temporary-stack rewrite is intentionally invasive and only works because the real stack pointer is restored later by assembly.
- Tracing is explicitly paused because the assembly wake path does not preserve normal call/return structure.

## Test/Build Signals
- Signature mismatches emit `KERN_ERR`.
- `__setup("acpi_sleep=", ...)` and `arch_initcall(init_s4_sigcheck)` are the main build/runtime registration points.
- 32-bit and 64-bit behavior diverges under `CONFIG_64BIT` and `CONFIG_SMP`, so both build variants matter.
