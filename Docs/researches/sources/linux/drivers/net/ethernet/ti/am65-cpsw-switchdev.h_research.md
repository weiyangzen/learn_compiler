# Research: sources/linux/drivers/net/ethernet/ti/am65-cpsw-switchdev.h

## Purpose
- Provides the compile-time interface between the AM65 CPSW NUSS core and optional switchdev support.
- Supplies helper behavior for setting SKB offload forwarding marks and registering/unregistering switchdev notifiers.

## Important APIs/Data Structures
- `am65_cpsw_nuss_set_offload_fwd_mark()` sets `skb->offload_fwd_mark` when switchdev is enabled; otherwise it is an empty inline.
- `am65_cpsw_switchdev_register_notifiers()` and `am65_cpsw_switchdev_unregister_notifiers()` are real functions when `CONFIG_TI_K3_AM65_CPSW_SWITCHDEV` is enabled and stubs otherwise.
- The header forward-depends on `struct am65_cpsw_common` being visible to callers through surrounding includes; it directly includes `linux/skbuff.h`.

## Control Flow
- Conditional compilation is the only control path. Enabled builds expose switchdev notifier registration and SKB mark mutation; disabled builds return `-EOPNOTSUPP` for registration, no-op unregister, and leave SKBs unmarked.

## Dependencies
- Depends on Linux SKB definitions and the Kconfig symbol `CONFIG_TI_K3_AM65_CPSW_SWITCHDEV`.
- The implementation side is `am65-cpsw-switchdev.c`; callers are primarily in `am65-cpsw-nuss.c`.

## Integration Points
- NUSS RX calls `am65_cpsw_nuss_set_offload_fwd_mark()` before handing SKBs to the stack.
- NUSS probe/register flow calls switchdev notifier registration through this header, and remove paths call unregister.
- The stubs let the NUSS core compile without switchdev support while keeping call sites simple.

## Risks
- Disabled switchdev builds return `-EOPNOTSUPP` from registration; the NUSS core guards most registration through config checks, so unguarded future callers should not treat that as fatal unexpectedly.
- The header uses `struct am65_cpsw_common *` without declaring the structure locally. It relies on include order from NUSS headers.

## Test/Build Signals
- Build signals include clean compilation with switchdev enabled and disabled.
- Runtime signals include RX SKBs carrying `offload_fwd_mark` only in enabled switchdev mode and notifier registration being skipped or successful according to configuration.
