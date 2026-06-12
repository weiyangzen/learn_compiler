# Research: sources/linux/drivers/mmc/host/sdhci-acpi.c

## Purpose
`sdhci-acpi.c` is the ACPI platform driver for SDHCI controllers. It selects host quirks and capabilities from ACPI HID/UID tables, applies Intel/Qualcomm/AMD slot-specific behavior, handles DMI board quirks, maps resources, registers the SDHCI host, and provides system/runtime PM.

## Important APIs and Data Structures
- `struct sdhci_acpi_chip` describes reusable SDHCI ops, quirks, caps, and PM caps.
- `struct sdhci_acpi_slot` describes per-HID/UID slot behavior: chip pointer, extra caps/quirks, flags, private size, and optional probe/remove/free/setup callbacks.
- `struct sdhci_acpi_host` wraps `struct sdhci_host` with slot metadata, runtime-PM policy, Intel state flags, and cacheline-aligned private storage.
- Intel support uses `struct intel_host`, `_DSM` function masks, high-speed capability filtering, voltage-switch DSM calls, Bay Trail IOSF setup, and an eMMC hardware reset callback.
- AMD support uses `struct amd_sdhci_host` to track tuned-clock and DLL state for HS200/HS400, with custom drive-strength selection, tuning, reset, and `set_ios`.

## Control Flow
Probe requires an ACPI companion, finds DMI quirks, looks up an `sdhci_acpi_slot` by HID/UID, powers up the ACPI device, optionally defers Bay Trail until IOSF is available, allocates an SDHCI host with private slot storage, maps IRQ and MMIO, invokes slot probe callbacks, applies chip and slot quirks/caps, configures GPIO card detect for SD slots, runs `sdhci_setup_host`, runs slot `setup_host`, and finally calls `__sdhci_add_host`.

Intel slot probe initializes DSM state, patches timeout clock for one known controller, overrides card-detect on BXT, and wraps signal voltage switching with DSM calls. Qualcomm slot probe optionally requests a second IRQ and clears vendor power-control interrupts. AMD slot probe reads capabilities, enables DDR/HS400 caps, forces broken preset handling, and replaces MMC host ops for drive strength, IOS, and tuning.

Suspend and runtime suspend mark retune when needed, suspend the SDHCI core, and optionally reset SD signal voltage through Intel DSM. Resume reruns the Bay Trail IOSF setting and resumes the core.

## Dependencies
The file depends on the SDHCI core (`sdhci.h`), ACPI device matching and DSM evaluation, platform resources, DMI matching, GPIO card-detect helpers, runtime PM, DMA mapping infrastructure, and on x86 Bay Trail IOSF MBI helpers when `CONFIG_X86` is enabled.

## Integration Points
- ACPI match table includes Intel (`80860F14`, `80865ACA`, etc.), Qualcomm (`QCOM8051`, `QCOM8052`), AMD (`AMDI0040`, `AMDI0041`), and generic entries.
- `sdhci_acpi_uids` maps HID/UID combinations to slot descriptors, which drive capabilities and callbacks.
- DMI quirks adjust signal voltage reset on suspend, write-protect reporting, card-detect polarity, and GPIO pull-up configuration for specific tablets/laptops.
- The driver registers as `"sdhci-acpi"` and uses SDHCI core entry points `sdhci_alloc_host`, `sdhci_setup_host`, `__sdhci_add_host`, `sdhci_remove_host`, and PM helpers.

## Risks
- Slot lookup may be NULL; generic defaults still run, but slot-specific callbacks/caps are absent.
- DMI quirks are board-specific and can regress card-detect, write-protect, or suspend behavior if matched too broadly.
- Intel DSM calls are optional and may return buffers or integers; malformed firmware objects are handled but platform behavior can still diverge.
- AMD HS400 handling depends on tuned-clock/DLL state surviving timing transitions correctly; reset must clear both.
- Qualcomm second IRQ setup stores state in slot private storage and must be freed only for the matching HID.

## Test and Build Signals
- Build signals include successful compilation with ACPI and SDHCI core enabled; x86 builds additionally cover IOSF MBI paths.
- Runtime signals are host registration for listed ACPI IDs, correct GPIO CD/WP setup, Intel voltage DSM logging, AMD HS200/HS400 tuning and DLL transitions, Qualcomm vendor IRQ handling, and suspend/runtime suspend with retune marking.
- Regression tests should cover DMI-quirked systems, Bay Trail deferred probe, AMD preset/drive-strength paths, and remove/error unwinding that invokes `free_slot`.
