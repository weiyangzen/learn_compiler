# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/lio_vf_rep.h

## Purpose
`lio_vf_rep.h` declares the private state and module-level API for LiquidIO VF representor support. It is the small interface between the representor implementation and the PF driver code that creates or destroys representors during switchdev/SR-IOV lifecycle transitions.

## Important APIs/Data Structures
- `LIO_VF_REP_REQ_TMO_MS` defines the intended representor request timeout constant.
- `LIO_VF_REP_STATS_POLL_TIME_MS` sets the representor stats polling cadence to 200 ms.
- `struct lio_vf_rep_desc` is netdev private data containing the parent PF netdev, representor netdev, owning `octeon_device`, cached firmware stats, delayed stats work, interface state flags, and firmware `ifidx`.
- `struct lio_vf_rep_sc_ctx` wraps a completion for soft-command context.
- Public functions are `lio_vf_rep_create()`, `lio_vf_rep_destroy()`, `lio_vf_rep_modinit()`, and `lio_vf_rep_modexit()`.

## Control Flow
The header has no executable control flow beyond declarations. Its structures are populated in `lio_vf_rep_create()`, updated by representor open/stop/stats paths, and torn down by `lio_vf_rep_destroy()`. Module init/exit functions register and unregister the netdevice notifier used by the implementation.

## Dependencies
- Requires Linux `struct net_device`, `atomic_t`, `struct completion`, and delayed-work types through including compilation units.
- Uses `struct octeon_device`, `struct lio_vf_rep_stats`, and `struct cavium_wk` from the LiquidIO shared headers.

## Integration Points
- Included by `lio_vf_rep.c`, and expected by the PF-side driver code that invokes representor creation/destruction.
- `struct lio_vf_rep_desc` instances live as `netdev_priv()` storage for representor net_devices.
- The stats and request structures referenced here are defined in `liquidio_common.h`, keeping the firmware ABI centralized.

## Risks
- The header relies on prior includes for several type declarations; include-order changes can expose missing forward declarations.
- `ifstate` uses LiquidIO interface-state bits shared with regular `struct lio`; misuse of incompatible bits would confuse open/stop checks.
- Changing polling constants or descriptor layout affects every representor netdev instance.

## Test/Build Signals
- Compile coverage should include `lio_vf_rep.c` with this header in normal LiquidIO PF builds.
- Representor lifecycle tests should confirm `netdev_priv()` size matches `struct lio_vf_rep_desc` expectations and delayed work is valid until cancellation.
