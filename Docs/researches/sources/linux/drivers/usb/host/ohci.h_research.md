# Research: sources/linux/drivers/usb/host/ohci.h

## Purpose
`ohci.h` is the shared private contract for the Linux OHCI host-controller driver. It defines hardware descriptor layouts, register maps, bit fields, per-controller state, endian helpers, root-hub helpers, quirk flags, and exported function declarations used by OHCI core and bus glue.

## Important APIs/data structures
- `struct ed`, `struct td`, and `struct ohci_hcca` mirror OHCI hardware DMA structures.
- `struct ohci_regs` models the memory-mapped OHCI register block, including root-hub registers and port status array.
- `urb_priv_t` tracks per-URB TD arrays, completion count, pending list node, and owning ED.
- `struct ohci_hcd` stores locks, registers, HCCA, schedule lists, descriptor pools, done-list state, root-hub state, quirk flags, watchdog state, debugfs state, and platform-private tail storage.
- Inline helpers convert HCD/OHCI pointers, access MMIO, convert descriptor endianness, read frame numbers, access ISO PSWs, reinitialize periodic timing, and read root-hub registers.

## Control flow
The header does not execute top-level flow, but its helpers are on critical paths. Bus glue sets quirk flags before `ohci_setup()`. Generic code uses endian helpers for every descriptor and register access. Queue code uses descriptor fields and masks to link ED/TD schedules. Hub code uses root-hub bit definitions and helpers. PM/restart code uses saved state fields in `struct ohci_hcd`.

## Dependencies
Depends on Linux USB HCD structures, DMA address types, list heads, spinlocks, timers, work structs, debugfs dentries, endian conversion APIs, and Kconfig symbols such as `CONFIG_USB_OHCI_BIG_ENDIAN_DESC`, `CONFIG_USB_OHCI_BIG_ENDIAN_MMIO`, `CONFIG_USB_OHCI_LITTLE_ENDIAN`, and `CONFIG_USB_PCI`.

## Integration points
Included by all listed OHCI source files. Provides exported declarations for bus drivers: `ohci_init_driver()`, `ohci_restart()`, `ohci_setup()`, `ohci_suspend()`, `ohci_resume()`, `ohci_hub_control()`, and `ohci_hub_status_data()`. `struct ohci_driver_overrides` is the main extension mechanism for standalone platform drivers.

## Risks
Hardware structure alignment and bit definitions must match the OHCI specification. Mixed-endian support is subtle because descriptors and MMIO can have different byte order and frame-number placement. `struct ohci_hcd` ends with flexible platform-private storage, so private data sizing through `ohci_init_driver()` must be correct. Quirk flag misuse can change unrelated code paths.

## Test/build signals
Build matrix should cover little-endian, big-endian descriptor, big-endian MMIO, mixed-endian, PCI and non-PCI configs, plus platforms using extra private data. Runtime signals include correct descriptor DMA operation, frame-number reads, root-hub status reads, ISO PSW interpretation, and no sparse/endian warnings from helper use.
