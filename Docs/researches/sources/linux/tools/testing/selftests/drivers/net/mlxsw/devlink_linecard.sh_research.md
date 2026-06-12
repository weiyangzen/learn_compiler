# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_linecard.sh

## Purpose
This shell selftest validates mlxsw devlink line card provisioning, unprovisioning, port instantiation, activation, and nested devlink device information for a selected line card slot.

## Important APIs and Data Structures
The script operates on `$DEVLINK_DEV` and required `$LC_SLOT`. Helpers query `devlink lc show`, wait for line-card state transitions, count associated devlink ports, read nested devlink handles, and inspect `devlink dev info` fields. Constants define the expected `16x100G` type and 16 ports.

## Control Flow
`setup_prepare()` requires line-card support and an explicit `LC_SLOT`. `unprovision_test()` drives the slot to `unprovisioned`. `provision_test()` verifies supported types, provisions `16x100G`, waits for expected state, checks that 16 ports appear, and validates nested devlink info. `activation_16x100G_test()` unprovisions, provisions, waits for `active`, brings two interfaces up, waits for link setup, and checks active firmware info.

## Dependencies
The test depends on mlxsw line-card hardware, devlink line-card support, jq, the forwarding `lib.sh` and `devlink_lib.sh` helpers, `$DEVLINK_DEV`, and `$LC_SLOT`. It does not create normal forwarding veth pairs during initial setup.

## Integration Points
It exercises devlink line-card control, nested devlink device exposure, port instantiation, and firmware/version reporting. It also briefly interacts with physical interfaces after activation.

## Risks
Provisioning and activation are hardware-stateful and can take time; timeouts may need platform tuning. The script intentionally skips if `LC_SLOT` is not supplied to avoid testing all slots accidentally. Cleanup only downs interfaces that were brought up.

## Test and Build Signals
Success is correct state transitions, expected provisioned type, expected port count, and readable nested devlink info fields. Failures are logged through `check_err`, and final status is `$EXIT_STATUS`.
