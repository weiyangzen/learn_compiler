# Research: sources/linux/drivers/net/pse-pd/pse_regulator.c

## Purpose
`pse_regulator.c` implements a minimal PSE controller backed by a single regulator. It targets simple PoDL-style power sourcing without automatic classification and exposes enable, disable, admin-state, and power-status operations through the generic PSE controller framework.

## Important APIs/Data Structures
- `struct pse_reg_priv` embeds `struct pse_controller_dev`, stores an exclusive `struct regulator *ps`, and caches PoDL admin state.
- `pse_reg_ops` implements `pi_get_admin_state`, `pi_get_pw_status`, `pi_enable`, and `pi_disable`.
- `pse_reg_probe()` is the platform-driver probe path.
- The OF compatible string is `podl-pse-regulator`.

## Control Flow
Probe allocates private data, requires an OF node, obtains the `pse` regulator exclusively, reads its current enable state to seed admin state, initializes a one-line PSE controller of type `ETHTOOL_PSE_PODL`, and registers it with `devm_pse_controller_register()`. Enabling and disabling the PI directly call `regulator_enable()` and `regulator_disable()` and update cached admin state only after success. Power status maps regulator enabled state to PoDL disabled or delivering.

## Dependencies
The driver depends on platform devices, device tree matching, the regulator consumer API, and the PSE controller framework declarations in `linux/pse-pd/pse.h`.

## Integration Points
The PSE core creates regulator-facing controls for consumers and ethtool operations. Device tree supplies the platform device and the named `pse` regulator. Network PHY/PSE consumers can acquire the PSE through the generic OF PSE control path once the controller is registered.

## Risks
The implementation caches admin state locally, so external regulator state changes can make admin state and power status diverge. It has no classification, power limit, voltage, or fault reporting callbacks. Because it obtains the regulator exclusively, probe can fail if another consumer already holds the same supply.

## Test/Build Signals
Build requires `CONFIG_PSE_CONTROLLER` and `CONFIG_PSE_REGULATOR`. Runtime signals include successful platform probe for `podl-pse-regulator`, successful exclusive lookup of regulator name `pse`, and ethtool/PSE status reporting disabled versus delivering as the backing regulator is toggled.
