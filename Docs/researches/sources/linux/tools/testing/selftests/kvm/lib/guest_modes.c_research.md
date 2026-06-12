# Research: sources/linux/tools/testing/selftests/kvm/lib/guest_modes.c

## Purpose
This file manages the guest mode matrix used by KVM selftests. It discovers supported address-size/page-size modes for the active architecture, records which modes are enabled, prints help, and iterates selected modes.

## Important APIs/data structures
Global `struct guest_mode guest_modes[NUM_VM_MODES]` stores support and enablement state. On ARM64 and RISC-V, `enum vm_guest_mode vm_mode_default` is selected dynamically. Public APIs include `guest_modes_append_default()`, `for_each_guest_mode()`, `guest_modes_help()`, and `guest_modes_cmdline()`.

## Control flow
`guest_modes_append_default()` is architecture-specific. Non-ARM64/RISC-V defaults to `VM_MODE_DEFAULT`; ARM64 queries IPA/page-size support and appends 52/48/40/36-bit modes; s390 probes CPU model for 47-bit physical addressing; RISC-V queries GPA bits and SATP mode. `guest_modes_cmdline()` disables all modes on first explicit selection and enables requested IDs. `for_each_guest_mode()` asserts support for every enabled mode before invoking the caller callback.

## Dependencies
The file depends on `guest_modes.h`, architecture processor helpers such as `aarch64_get_supported_page_sizes()` and `riscv64_get_satp_mode()`, and KVM capability/device attribute helpers.

## Integration points
Many selftests call `guest_modes_append_default()` and then `for_each_guest_mode()` to run the same test across guest address/page configurations. Command-line `-m` handling in tests routes through `guest_modes_cmdline()`.

## Risks
The discovered default mode can be `NUM_VM_MODES` until at least one supported mode is found; assertions guard this. Support decisions depend on temporary KVM VM/vCPU creation and architecture-specific capabilities.

## Test/build signals
Help output lists mode IDs and support status. Runtime build coverage is architecture-gated by preprocessor conditionals; failures usually indicate no supported mode or an unsupported explicitly selected mode.
