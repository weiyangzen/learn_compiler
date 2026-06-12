# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum1_mr_tcam.c

## Purpose

`spectrum1_mr_tcam.c` implements Spectrum-1 multicast routing TCAM operations. It allocates separate IPv4 and IPv6 multicast TCAM regions, manages route ordering with `parman`, writes route entries to hardware, and exposes generic multicast-route TCAM callbacks.

## Important APIs/Data Structures

- `struct mlxsw_sp1_mr_tcam_region` stores the owning `mlxsw_sp`, hardware RTAR key type, a `parman` instance, and priority buckets.
- `struct mlxsw_sp1_mr_tcam` contains one region per `enum mlxsw_sp_l3proto`.
- `struct mlxsw_sp1_mr_tcam_route` stores the `parman_item` and selected `parman_prio` for each route.
- `mlxsw_sp1_mr_tcam_region_parman_ops` defines base count `16`, resize step `16`, LSORT algorithm, and callbacks for hardware resize/move.
- `mlxsw_sp1_mr_tcam_ops` exports init/fini and route create/destroy/update callbacks.

## Control Flow

Init first requires `ACL_MAX_TCAM_RULES`, then allocates IPv4 and IPv6 multicast regions with `RTAR`. Each region creates a `parman`, allocates priority objects for SG, star-G, and catchall route priorities, and initializes those priorities. Route creation adds a `parman_item` to the protocol region and priority bucket, then writes the route with `RMFT2`. Route destroy removes the hardware entry and then removes the `parman` item. Route update rewrites the existing `RMFT2` entry with a new action block. When `parman` needs capacity or compaction, resize is translated to `RTAR RESIZE` and movement is translated to `RRCR MOVE`.

## Dependencies

The file depends on `linux/parman.h` for ordered allocation and movement, `reg.h` for RTAR/RMFT2/RRCR packing, `spectrum.h` for route protocol and ops definitions, `core_acl_flex_actions.h` for action block access, and `spectrum_mr.h` for multicast route keys.

## Integration Points

`spectrum.c` selects `mlxsw_sp1_mr_tcam_ops` for Spectrum-1. Generic multicast routing code calls these callbacks to create, delete, and update hardware multicast routes. Action blocks come from the ACL flex action subsystem, and route keys supply VR, source/group, masks, and L3 protocol.

## Risks

- The region resize callback rejects counts above `ACL_MAX_TCAM_RULES`; missing or incorrect firmware resource values break init or route scaling.
- Hardware route removal ignores most fields but still depends on protocol and VRID matching the original entry context.
- `parman_move()` writes hardware moves without error propagation because the callback is `void`; register-write failures during moves cannot be reported to the caller.
- IPv4 and IPv6 regions are separate but share route-priority enum semantics. Incorrect protocol selection writes entries to the wrong hardware key type.
- Fini assumes both regions were initialized when called after successful init.

## Test/Build Signals

Build signals include correct `parman` API usage and register packer availability. Runtime signals include successful RTAR allocation for IPv4 and IPv6 regions, route insertion/removal/update via RMFT2, successful TCAM growth under multicast route pressure, route priority ordering, and no failures when `parman` triggers hardware moves.
