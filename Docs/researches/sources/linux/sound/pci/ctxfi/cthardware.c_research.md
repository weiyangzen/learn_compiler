# Research: sources/linux/sound/pci/ctxfi/cthardware.c

## Purpose

`cthardware.c` is the generic factory and bitfield helper layer for X-Fi chip-specific hardware objects. It selects the 20K1 or 20K2 backend, stores common PCI/model fields, destroys the backend, and provides shared bitfield get/set helpers.

## Important APIs and Data Structures

- `create_hw_obj()` selects `create_20k1_hw_obj()` or `create_20k2_hw_obj()` based on `enum CHIPTYP`, then fills `pci`, `chip_type`, and `model`.
- `destroy_hw_obj()` selects the backend destructor based on PCI device ID `0x0005` for 20K1 or `0x000B` for 20K2.
- `get_field()` extracts a value from a shifted bit mask.
- `set_field()` clears and writes a value into a shifted bit mask.

## Control Flow

ATC setup calls `create_hw_obj()` after identifying chip family and model. On success, the returned `struct hw` contains a backend-specific operation table. Teardown calls `destroy_hw_obj()`, which dispatches to the matching backend destructor. Hardware backends use `get_field()` and `set_field()` for register control-block manipulation.

## Dependencies

The file depends on `cthardware.h`, backend headers `cthw20k1.h` and `cthw20k2.h`, Linux PCI declarations, and `WARN_ON()` from bug helpers.

## Integration Points

`ctatc.c` is the main factory consumer. `cthw20k1.c` and `cthw20k2.c` are backend providers. Higher-level resource managers interact only with the `struct hw` method table returned here.

## Risks

Creation dispatch uses `chip_type`, while destruction dispatch uses `hw->pci->device`; any mismatch can select the wrong destructor. `get_field()` and `set_field()` warn and no-op on zero masks but otherwise assume masks are contiguous enough for simple shift semantics. Backend creation must fully initialize required function pointers before ATC uses them.

## Test and Build Signals

Build signals are successful linkage with both backend objects. Runtime signals include correct backend selection for 20K1/20K2 devices, successful ATC hardware initialization, and no `WARN_ON(!field)` reports from register bitfield operations.
