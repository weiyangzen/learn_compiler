# Research: sources/linux/include/linux/usb/ehci_def.h

## Purpose
This header describes the EHCI host-controller MMIO register layout and bit definitions.

## Important APIs/Data Structures
`struct ehci_caps` models capability registers such as cap/version, structural parameters, capability parameters, and port routing. `struct ehci_regs` models operational registers including command, status, interrupts, frame index, schedule bases, config flag, port status/control, USBMODE, HOSTPC, Broadcom instruction registers, and USBMODE extension. Macros decode and compose individual register fields.

## Control Flow
There is no function flow; EHCI drivers read/write fields through these structures and macros during reset, schedule control, interrupt handling, port management, and platform-specific setup.

## Dependencies
It includes `linux/usb/ehci-dbgp.h` and assumes helper predicates such as endian handling exist in including EHCI code.

## Integration Points
EHCI HCD implementations use this header as the hardware register ABI.

## Risks
MMIO layout, endianness, write-one-to-clear port bits, and nonstandard unions are hardware-sensitive. Incorrect masks can reset ports or corrupt schedules.

## Test/Build Signals
Signals include EHCI HCD builds, host-controller probe/reset, port connect/disconnect tests, interrupt handling, and suspend/resume on varied EHCI hardware.
