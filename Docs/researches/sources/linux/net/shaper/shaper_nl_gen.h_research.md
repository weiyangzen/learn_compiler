# Research: sources/linux/net/shaper/shaper_nl_gen.h

## Purpose
`shaper_nl_gen.h` is the generated header connecting the YNL-generated net shaper family glue to the handwritten implementation. It declares common nested policies, generic-netlink pre/post hooks, operation handlers, and the family object.

## Important APIs/Data Structures
It defines `NET_SHAPER_MAX_HANDLE_ID` and declares `net_shaper_handle_nl_policy`, `net_shaper_leaf_info_nl_policy`, all `net_shaper_nl_*` callback functions, and `extern struct genl_family net_shaper_nl_family`.

## Control Flow
The header has no runtime control flow. It allows `shaper_nl_gen.c` to compile generated op tables against implementation callbacks and allows `shaper.c` to include the family declaration for registration.

## Dependencies
It includes generic netlink headers and `<uapi/linux/net_shaper.h>`. The generated comments identify `Documentation/netlink/specs/net_shaper.yaml` and `tools/net/ynl/ynl-regen.sh` as the authoritative source.

## Integration Points
`shaper.c` includes this header and implements the declared functions. `shaper_nl_gen.c` includes it to export policies and the family definition. Kbuild compiles both files through `net/shaper/Makefile`.

## Risks
Manual changes can desynchronize the header from generated source or UAPI constants. The maximum handle id is used by implementation code to encode handle scope/id into xarray indexes, so value drift would break handle validation and allocation.

## Test/Build Signals
A compile test verifies callback signatures, policy declarations, and family linkage. Regeneration from the YAML spec should reproduce compatible declarations.
