# Research: sources/linux/arch/arm64/kernel/head.S

## Purpose
Implements the earliest arm64 kernel entry path: boot image header, MMU-state recording, boot-argument preservation, EL setup, initial idmap creation, primary/secondary CPU bring-up, and the handoff into the position-independent early mapper.

## Important APIs/Data Structures
Key labels are `primary_entry`, `record_mmu_state`, `preserve_boot_args`, `init_kernel_el`, `secondary_holding_pen`, `secondary_entry`, `secondary_startup`, `__enable_mmu`, and `__primary_switch`. It also embeds the Linux image header fields and EFI header glue through `image.h` and `efi-header.S` macros.

## Control Flow
Primary boot enters with MMU off or on, records that state, preserves x0 boot args, creates the initial idmap, cleans or invalidates the relevant cache lines, initializes EL1/EL2 state, runs `__cpu_setup`, and jumps into `__primary_switch`. `__primary_switch` enables the MMU on the temporary tables and calls `__pi_early_map_kernel` to build the real kernel mapping and relocate if needed. Secondary CPUs loop in a holding pen or enter directly, run EL init plus `__cpu_setup`, enable the MMU, finalize EL2 state, initialize task/ptrauth context, and branch into `secondary_start_kernel`.

## Dependencies
Depends on numerous assembler macros and constants from boot, page-table, EL2, pointer-auth, KVM, and virtualization headers. It directly calls into PI code (`__pi_create_init_idmap`, `__pi_early_map_kernel`) and low-level cache/MMU helpers supplied elsewhere in the arm64 tree.

## Integration Points
This file is the integration root for firmware/bootloader handoff, EFI-stub boot, early page-table setup, KASLR-capable relocation, hypervisor-stub vector installation, and SMP secondary startup. Everything later in arch init assumes its register conventions and page-table handoff are correct.

## Risks
This is failure-intolerant code: wrong endianness handling, bad MMU-state transitions, unsupported granule detection, or early cache maintenance bugs prevent boot entirely. The boundary between the idmap, relocated kernel, and EL2/VHE transitions is especially sensitive, and secondary CPUs can intentionally park forever on feature mismatches.

## Test/Build Signals
Signals are mostly structural: linker-visible image header fields, `SYM_*` entry labels, and feature-gated code for 52-bit VA and VHE. Runtime diagnostics are minimal at this stage; failure is generally via parked CPUs or not reaching later boot code.
