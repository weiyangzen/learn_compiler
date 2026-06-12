# Research: sources/linux/drivers/net/dsa/b53/b53_regs.h

## Purpose
This header defines the B53 register map: page IDs, register offsets, bit masks, field shifts, and variant-specific aliases used by the common B53 implementation and all register-access backends.

## Important APIs/data structures
The important definitions are page constants such as `B53_CTRL_PAGE`, `B53_MGMT_PAGE`, `B53_ARLIO_PAGE`, `B53_VLAN_PAGE`, `B53_JUMBO_PAGE`, `B53_EAP_PAGE`, `B53_EEE_PAGE`, and `B53_CFP_PAGE`; register macros such as `B53_PORT_CTRL(i)`, `B53_PVLAN_PORT_MASK(i)`, `B53_VLAN_PORT_DEF_TAG(i)`, and ARL search/result offsets; and field masks for port state, switch forwarding, Broadcom tags, ageing, mirroring, VLAN table access, jumbo frames, EAP, and EEE.

## Control flow
The header itself has no runtime control flow. Runtime code consumes these constants to compose register operations for reset, forwarding, VLAN table read/write, ARL lookup/update/search, bridge isolation, flood control, tagging, phylink overrides, MIB reads, jumbo MTU, and EEE enablement.

## Dependencies
It depends on generic bit helpers such as `BIT`, `BIT_ULL`, `GENMASK`, and `GENMASK_ULL` made available through included kernel headers in users. It is included by `b53_priv.h`, so the register definitions are available to common code and backends.

## Integration points
`b53_common.c` uses most definitions to implement DSA operations. Access backends do not interpret switch semantics but use these offsets indirectly through common calls. `b53_serdes.h` defines an additional non-standard SerDes page outside this file, while SRAB defines its bridge-local registers in its own source.

## Risks
A wrong offset or mask affects hardware directly and can be difficult to detect at compile time. Several definitions have variant-specific names (`_25`, `_63XX`, `_9798`, `_89`) and must be selected by chip-family logic. Some register widths differ by chip family, so callers must pair each offset with the correct read/write width.

## Test/build signals
Build signals are mostly compile-time: macros must be visible and type-compatible for all B53 sources. Runtime validation comes from switch setup paths exercising port control, VLAN table operations, ARL operations, Broadcom tag setup, mirroring, jumbo MTU, and EEE on supported chip families.
