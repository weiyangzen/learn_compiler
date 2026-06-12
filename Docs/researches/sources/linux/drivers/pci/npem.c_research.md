# Research: sources/linux/drivers/pci/npem.c

## Purpose

This file exposes PCIe Native PCIe Enclosure Management and ACPI _DSM PCIe SSD status LED indications as Linux LED class devices. It lets userspace control enclosure state indicators such as locate, fail, rebuild, hot spare, disabled, and vendor-specific states.

## Important APIs/Data Structures

- `struct indication` maps NPEM bit values to LED labels.
- `struct npem_ops` abstracts the direct NPEM register backend and ACPI _DSM backend.
- `struct npem` stores the PCI device, backend, lock, capability offset, supported indications, cached active indications, and flexible LED array.
- `pci_npem_create()` detects _DSM or native NPEM support and registers LEDs.
- `pci_npem_remove()` unregisters LEDs and frees state.
- `brightness_get()` and `brightness_set()` are the LED class callbacks.

## Control Flow

Creation prefers ACPI _DSM if the device supports all required functions; otherwise it searches for the NPEM extended capability and checks `PCI_NPEM_CAP_CAPABLE`. `pci_npem_init()` filters supported indication bits, allocates one `npem_led` per supported indication, composes LED names using the PCI device name, and registers each LED class device.

Active indication state is initialized lazily on the first LED get or set, which avoids early _DSM calls before platform dependencies such as IPMI OpRegions are ready. Direct NPEM writes set the enable bit, poll command-complete status, then reread control state. _DSM writes evaluate SET_STATE and accept success or partial-application status when allowed by the firmware response.

## Dependencies

The file depends on PCI config-space access, PCIe NPEM register definitions, ACPI DSM evaluation, Linux LED class devices, mutexes, polling helpers, and internal PCI device lifecycle hooks declared in `pci.h`.

## Integration Points

PCI core device setup calls `pci_npem_create()` for eligible devices and removal calls `pci_npem_remove()`. The LED subsystem exposes the per-indication interfaces under the device. ACPI firmware can override native register access through the PCIe SSD status LED DSM.

## Risks

The direct register backend treats every control write as a command and must wait for command completion. Incorrect cache updates can make LED get/set disagree with hardware. The _DSM backend may report partial application, so callers must tolerate firmware refusing some requested bits. The initialization loop filters with backend-supported bits but iterates the native indication table, which relies on shared bit/name compatibility for DSM-supported indications.

## Test/Build Signals

- Build signal: requires PCI, ACPI paths when DSM is enabled, and LED class support.
- Probe signal: logs "Configuring ..." with either native NPEM or _DSM backend.
- Runtime signal: LED class devices appear with labels like `enclosure:locate` and brightness changes update active indication bits.
- Error signal: failed DSM evaluation, command timeout, or LED registration failure prevents or tears down registration cleanly.
