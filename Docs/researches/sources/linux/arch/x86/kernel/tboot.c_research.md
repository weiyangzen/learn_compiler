# Research: sources/linux/arch/x86/kernel/tboot.c

## Purpose
Implements runtime support for Intel Trusted Boot (tboot/TXT) on x86. It detects the measured-launch shared page, builds an identity-mapped trampoline for tboot shutdown code, coordinates sleep/shutdown handoff, exposes debug log access, and can source a DMA-protected DMAR table from the TXT heap.

## Important APIs and Data Structures
- `tboot_enabled()` and `tboot_probe()` establish whether tboot is active.
- `tboot_shutdown()` is the core handoff into tboot shutdown code.
- `tboot_create_trampoline()`, `map_tboot_pages()`, and `map_tboot_page()` build executable identity mappings.
- `tboot_sleep()` and `tboot_extended_sleep()` wire ACPI sleep hooks.
- `tboot_get_dmar_table()` retrieves a protected DMAR copy from the TXT heap.
- Central state is the shared `struct tboot *tboot`.

## Control Flow
Early boot `tboot_probe()` validates the shared-page address from `boot_params`, maps it with a fixmap, and checks the tboot UUID/version. Later `tboot_late_init()` builds the shutdown trampoline, registers a CPUHP callback to wait for APs entering wait-for-SIPI state, creates optional debugfs log access, and installs ACPI sleep callbacks. During shutdown or sleep, `tboot_shutdown()` optionally prepares MAC regions for S3, writes the requested shutdown type into the shared page, switches to the specially built identity page tables, and jumps to `tboot->shutdown_entry`. Separately, `tboot_get_dmar_table()` maps TXT config space and heap structures to retrieve a DMA-protected DMAR table for Intel IOMMU setup.

## Dependencies
Depends on x86 fixmap/page-table helpers, E820 memory map validation, ACPI sleep infrastructure, CPU hotplug notifications, debugfs, TXT register mappings, and low-level real-mode wakeup metadata.

## Integration Points
Connected to boot parameter parsing, late init, ACPI suspend/shutdown, CPU hotplug teardown, DMAR table sourcing, and optional debug logging. `native_play_dead()` in `smpboot.c` also calls `tboot_shutdown(TB_SHUTDOWN_WFS)`.

## Risks
This code executes at privileged, failure-sensitive boundaries: shutdown, suspend, and DMA/IOMMU trust setup. Incorrect mapping of the tboot trampoline or corrupted shared-page data can panic the kernel or hand off to invalid code. The DMAR override path intentionally leaves TXT heap mappings live because later IOMMU code needs them.

## Test/Build Signals
Signals include successful measured-launch detection, clean tboot-assisted shutdown/suspend, readable `debugfs` log output, and proper DMAR parsing on TXT systems. Much of the code is effectively exercised only on specific Intel TXT/tboot platforms.
