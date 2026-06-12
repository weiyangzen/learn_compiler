# Research: sources/linux/drivers/thunderbolt/tunnel.h

## Purpose

`tunnel.h` declares the Thunderbolt tunnel abstraction and public tunneling API. It defines tunnel types, tunnel state, event types, the `struct tb_tunnel` callback contract, constructor/discovery functions for each tunnel class, lifecycle functions, bandwidth helpers, and logging macros used by `tunnel.c` and Thunderbolt domain code.

## Important APIs/Data Structures

- `enum tb_tunnel_type` identifies PCIe, DisplayPort, DMA, and USB3 tunnels.
- `enum tb_tunnel_state` distinguishes inactive, activating, and fully active tunnels.
- `struct tb_tunnel` owns reference counting, domain pointer, source/destination ports, callback hooks, list membership, type/state, bandwidth limits/allocation state, DP DPRX work state, optional activation callback, and a counted flexible array of `struct tb_path *`.
- Constructor/discovery declarations cover PCIe, DP, DMA, and USB3 paths: `tb_tunnel_discover_*()` and `tb_tunnel_alloc_*()`.
- Lifecycle and inspection declarations include `tb_tunnel_put()`, `tb_tunnel_activate()`, `tb_tunnel_deactivate()`, `tb_tunnel_is_active()`, `tb_tunnel_is_invalid()`, and `tb_tunnel_port_on_path()`.
- Bandwidth API declarations provide maximum, allocated, requested allocation, consumed, release, and reclaim operations.
- Type helpers `tb_tunnel_is_pci()`, `tb_tunnel_is_dp()`, `tb_tunnel_is_dma()`, `tb_tunnel_is_usb3()`, and `tb_tunnel_direction_downstream()` simplify callers.
- Logging macros format tunnel endpoints and type for `tb_WARN`, `tb_warn`, `tb_info`, and `tb_dbg`.

## Control Flow

Callers normally create or discover a tunnel through a protocol-specific API, add it to domain state using the `list` member outside this header, activate it with `tb_tunnel_activate()`, query or adjust bandwidth while it is active, and eventually deactivate and drop it with `tb_tunnel_deactivate()` and `tb_tunnel_put()`.

The callback fields in `struct tb_tunnel` define protocol-specific control flow. `pre_activate` runs before path activation, `activate` toggles endpoint hardware, `post_deactivate` runs after paths are torn down, `destroy` releases memory-side resources, and bandwidth callbacks implement optional dynamic bandwidth behavior. DP-specific fields track delayed DPRX completion and callback delivery; USB3-specific fields track allocated up/down bandwidth.

The event enum gives common vocabulary to domain event generation: activated, changed, deactivated, low bandwidth, and insufficient bandwidth. The type and direction helper inlines let higher-level code branch on tunnel class without inspecting implementation details.

## Dependencies

- Includes local `tb.h` for `struct tb`, `struct tb_port`, `struct tb_path`, route/port helpers, logging functions, `ktime_t`, delayed work, lists, and kernel primitives that appear through included Thunderbolt headers.
- Depends on `tunnel.c` for all non-inline implementations.
- Uses kernel attributes such as `__counted_by(npaths)` for the flexible path array.

## Integration Points

- This header is the contract between the Thunderbolt connection manager/domain code and protocol-specific tunnel implementation in `tunnel.c`.
- KUnit tests in `test.c` include this header to allocate tunnels and inspect `struct tb_tunnel`/path fields directly.
- DP activation callbacks allow display-related code to be notified when DPRX capability polling finishes.
- Bandwidth methods give higher-level bandwidth arbitration code a uniform interface over DP and USB3 capabilities, while unsupported tunnel types return `-EOPNOTSUPP` from the implementation.
- Logging macros standardize endpoint formatting for all tunnel diagnostics.

## Risks

- `struct tb_tunnel` exposes many fields directly. Callers can accidentally rely on internal state such as path ordering, DP DPRX flags, or USB3 allocation fields rather than using helper functions.
- Logging macros dereference `src_port`, `dst_port`, and their switches. They are unsafe for incomplete discovered tunnels whose destination may be `NULL` unless used after validation.
- The callback contract is implicit: callbacks must know which operations may touch hardware, which run during activation/deactivation, and which are called during destruction only.
- Flexible-array ownership requires every `paths[]` entry allocated by constructors to be freed exactly once by `tb_tunnel_put()`/destroy logic.

## Test/Build Signals

- Build signals include successful compilation of all users against the declared function signatures and the counted flexible-array field.
- `test.c` provides direct coverage for constructor outputs, `tb_tunnel_is_*`-relevant types, `tb_tunnel_port_on_path()`, DMA matching, and credit-related fields in `struct tb_tunnel` paths.
- Runtime signals come from successful tunnel activation/deactivation, correct `tb_tunnel_is_active()` state transitions, and expected bandwidth helper return codes for active versus inactive tunnels.
