# Research: sources/linux/drivers/net/ethernet/ti/cpsw_switchdev.h

## Purpose
`cpsw_switchdev.h` declares the minimal switchdev interface shared between the CPSW switchdev front-end and its switchdev event implementation.

## Important APIs/Data Structures
- `cpsw_port_dev_check(const struct net_device *dev)` identifies CPSW netdevs that should receive switchdev handling.
- `cpsw_switchdev_register_notifiers(struct cpsw_common *cpsw)` registers CPSW switchdev notifier blocks.
- `cpsw_switchdev_unregister_notifiers(struct cpsw_common *cpsw)` unregisters those notifier blocks.
- The header includes `<net/switchdev.h>` for switchdev types and relies on `struct cpsw_common` being visible to consumers through included CPSW private headers or forward declarations in compilation units.

## Control Flow
- This header has no executable control flow.
- `cpsw_new.c` provides `cpsw_port_dev_check` and calls register/unregister during probe/remove.
- `cpsw_switchdev.c` implements notifier registration and calls `cpsw_port_dev_check` in switchdev dispatch filters.

## Dependencies
- Depends on Linux switchdev definitions and netdevice declarations from included kernel headers.
- Depends conceptually on `struct cpsw_common` from `cpsw_priv.h`, though the header itself only uses pointers.

## Integration Points
- This is the boundary between `cpsw_new.c` and `cpsw_switchdev.c`.
- The header is not used by the legacy `cpsw.c` driver, keeping switchdev registration isolated to the newer front-end.

## Risks
- `cpsw_port_dev_check` is implemented in the front-end, so switchdev behavior depends on the netdev ops identity and current CPSW mode.
- Register/unregister functions manage global notifier blocks; incorrect probe/remove ordering can leave notifiers active after device teardown.
- Lack of an explicit forward declaration for `struct cpsw_common` in the header relies on consumer include ordering or permissive pointer-to-undeclared-struct handling in prototypes.

## Test/Build Signals
- Compile `cpsw_new.c` and `cpsw_switchdev.c` together to validate prototypes and symbol resolution.
- Runtime probe/remove should register and unregister switchdev notifiers without duplicate-registration or dangling-notifier warnings.
