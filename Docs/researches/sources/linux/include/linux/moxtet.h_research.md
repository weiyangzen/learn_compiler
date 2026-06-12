# Research: sources/linux/include/linux/moxtet.h

## Purpose
`moxtet.h` defines the Turris Mox module configuration bus interface for module discovery, driver registration, device I/O, and IRQ mapping.

## Important APIs/Data Structures
It defines CPU/module ID enums, `TURRIS_MOX_MAX_MODULES`, `MOXTET_NIRQS`, `struct moxtet` with module arrays and IRQ domain/chip state, `struct moxtet_driver`, `struct moxtet_device`, conversion helpers, driver registration macros, and device read/write helpers.

## Control Flow
The bus driver discovers up to ten modules, creates `moxtet_device` instances, matches them against a `moxtet_driver` ID table, and uses the bus read/write helpers to exchange module configuration bytes. IRQ state is represented through an irqdomain with masked/existing bitmaps and per-IRQ module positions.

## Dependencies
It depends on the device model, IRQ core, irqdomains, mutexes, modules through registration macros, and optional debugfs dentries.

## Integration Points
Used by the Turris Mox bus controller and module drivers for SFP, PCI, Topaz, Peridot, USB3, and bridge modules.

## Risks
Module ordering and IDs are hardware-defined; incorrect indexing can address the wrong module. IRQ position bookkeeping must track discovered modules and masking state. Driver registration must preserve module owner references.

## Test/Build Signals
Build signals include MOXTET bus and module driver compilation with IRQ/debugfs variants. Runtime signals include module enumeration, driver probe matching, device read/write success, and IRQ delivery through the domain.
