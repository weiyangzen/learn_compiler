# Research: sources/linux/drivers/phy/phy-common-props-test.c

## Purpose
This file is a KUnit test module for the common PHY polarity property helpers in `phy-common-props.c`. It constructs software firmware nodes with synthetic `rx-polarity`, `rx-polarity-names`, `tx-polarity`, and `tx-polarity-names` properties, then verifies lookup, defaulting, count validation, and unsupported-value behavior.

## Important APIs/Data Structures
The tests use `struct property_entry` arrays to model firmware properties, `fwnode_create_software_node()` and `fwnode_remove_software_node()` for lifecycle, and KUnit assertions/expectations for result checking. The API under test is `phy_get_manual_rx_polarity()`, `phy_get_rx_polarity()`, and `phy_get_manual_tx_polarity()`. The expected values come from `PHY_POL_NORMAL`, `PHY_POL_INVERT`, and `PHY_POL_AUTO`.

## Control Flow
Each test creates a software node, calls one polarity helper with a mode name such as `sgmii`, validates the returned status and value, then removes the node. RX and TX paths are tested symmetrically: missing property defaults to normal, one unnamed property applies globally, matching names select the indexed value, `default` names provide fallback, count mismatches fail with `-EINVAL`, missing names without a usable default fail with `-EINVAL`, and unsupported `AUTO` in manual helpers fails with `-EOPNOTSUPP`.

## Dependencies
The file depends on KUnit, software-node/property APIs, `linux/phy/phy-common-props.h`, and `dt-bindings/phy/phy.h`. It does not touch hardware and can run as a kernel unit-test module.

## Integration Points
The `kunit_test_suite(phy_common_props_test_suite)` macro registers the suite named `phy-common-props`. It is an executable specification for the exported common property helpers used by PHY drivers that need per-mode RX/TX polarity configuration.

## Risks
The tests cover successful and malformed property shapes but do not cover allocation failure inside the implementation. The helper error messages are not asserted, so diagnostics could regress while status codes remain stable. The software-node setup must stay aligned with firmware property parser semantics.

## Test/Build Signals
Build signal is the module compiling with KUnit and `phy-common-props` declarations visible. Runtime signal is all 16 KUnit cases passing in the `phy-common-props` suite.
