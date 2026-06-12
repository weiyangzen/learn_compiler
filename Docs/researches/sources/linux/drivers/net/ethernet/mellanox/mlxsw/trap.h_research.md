# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/trap.h

## Purpose
This header is the numeric trap ID catalog for mlxsw hardware. It assigns hardware trap identifiers for packet traps, mirror sessions, discard reasons, routing exceptions, control protocols, ACL traps, and asynchronous firmware or port events.

## Important APIs/Data Structures
The primary anonymous enum defines packet trap IDs from low-level Ethernet/EMAD and L2 control traps through routing, tunnel, discard, ACL, and mirror-session IDs. `MLXSW_TRAP_ID_MAX` caps the packet trap ID space at `0x3FF`. `enum mlxsw_event_trap_id` defines event trap IDs for firmware/device events such as fatal firmware events, port up/down, module plug/unplug, temperature warnings, PTP FIFO notifications, downstream device status, binary code transfer, and port mapping changes.

## Control Flow
The file contains no executable control flow. Other modules select constants from these enums when defining listeners, trap tables, event subscriptions, and mirror session mappings.

## Dependencies
The header is self-contained and has no includes. It depends conceptually on the hardware register and firmware ABI: changing numeric values would change the meaning of trap programming across the driver.

## Integration Points
`spectrum_trap.c` maps devlink traps to these hardware IDs through listener macros. `spectrum_span.h` documents that SPAN session IDs correspond to `MLXSW_TRAP_ID_MIRROR_SESSION0` through `MLXSW_TRAP_ID_MIRROR_SESSION7`. Core event handling uses `enum mlxsw_event_trap_id` for non-packet notifications.

## Risks
Numeric stability is critical; adding, renaming, or reusing IDs can break hardware trap dispatch or devlink reporting. Mirror session IDs must remain contiguous for code that derives IDs from a session number. Event IDs share the namespace visually but are separated into a distinct enum, so callers must use the correct type/context.

## Test/Build Signals
Build signals come from listener tables compiling with these constants. Runtime signals include correct packet trap delivery, devlink trap reports matching expected reasons, mirror-to-CPU session delivery, and successful handling of asynchronous firmware/port/PTP events.
