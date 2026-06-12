# Research: sources/linux/drivers/input/keyboard/goldfish_events.c

## Purpose
This platform driver exposes the Goldfish emulator event device as a Linux input device. It imports device name, supported event bitmaps, and absolute-axis parameters from memory-mapped pages, then forwards triple-word events delivered by IRQ.

## Important APIs/Data Structures
- `struct event_dev`: input device, IRQ, MMIO base, and flexible device-name storage.
- Goldfish register/page constants: `REG_READ`, `REG_SET_PAGE`, `REG_LEN`, `REG_DATA`, `PAGE_NAME`, `PAGE_EVBITS`, and `PAGE_ABSDATA`.
- `events_import_bits()` and `events_import_abs_params()` initialize input capabilities from emulator-provided MMIO data.

## Control Flow
Probe gets IRQ and memory resource, maps a 4 KiB region, reads the name length and name bytes from `PAGE_NAME`, allocates state and input device, imports all major input bitmaps, imports ABS params for supported axes, requests IRQ, and registers input.

Each interrupt reads `type`, `code`, and `value` from `REG_READ`, passes them to `input_event()`, and syncs.

## Dependencies
- Platform device resources, MMIO access, input core, IRQ handling, OF and ACPI matching.
- OF compatible `google,goldfish-events-keypad`; ACPI ID `GFSH0002`.

## Integration Points
- Registers platform driver `goldfish_events`.
- Bridges emulator-defined input capabilities directly to the Linux input subsystem with `BUS_HOST`.

## Risks
- The driver trusts the emulator MMIO protocol for lengths and event types; malformed capability pages can expose unexpected input bits.
- IRQ handler reads exactly three words per event, so host/device protocol drift would corrupt event interpretation.
- The mapped size is fixed to 4096 bytes rather than derived from resource size.

## Test/Build Signals
- Build requires platform, MMIO, input, IRQ, and optional OF/ACPI.
- Runtime validation should show the emulator-provided input name, supported bits, ABS ranges, and event delivery matching the Goldfish host model.
