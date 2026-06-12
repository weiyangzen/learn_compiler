# Research: sources/linux/drivers/md/dm-mpath.h

## Purpose
`dm-mpath.h` is the small public-private header shared by the multipath target and path-selector implementations. It defines the path object passed to selectors and declares the callback used by hardware path-group initialization to notify completion.

## Important APIs/Data Structures
`struct dm_path` contains a read-only `struct dm_dev *dev` and an opaque `void *pscontext` for path-selector-specific state. `dm_pg_init_complete()` is declared for asynchronous hardware handler completion and is implemented by `dm-mpath.c`.

## Control Flow
Path selectors receive `struct dm_path` objects during path addition and selection. The multipath target owns the enclosing `pgpath` object and converts between `dm_path` and internal state. Hardware handler initialization eventually calls `dm_pg_init_complete()` to hand control back to the multipath state machine.

## Dependencies
The header forward-declares `struct dm_dev` and otherwise depends only on includers for concrete Device Mapper definitions. It is included by `dm-path-selector.h` and `dm-mpath.c`.

## Integration Points
This header is the contract between multipath core and selector modules. The `pscontext` field is intentionally opaque so each selector can attach private per-path metadata without exposing its layout to the multipath core.

## Risks
Because `dev` is documented read-only, selectors must not mutate or release the device reference. Incorrect `pscontext` ownership in selector implementations can leak or corrupt per-path state. The header provides no lifetime checks; multipath core and selectors must coordinate through callback order.

## Test/Build Signals
Successful build of `dm-mpath.c`, `dm-path-selector.c`, and path selector modules confirms the header contract. Runtime validation is indirect through multipath target creation, selector path addition/selection, and hardware handler completion.
