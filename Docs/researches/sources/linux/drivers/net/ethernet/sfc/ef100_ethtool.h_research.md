# Research: sources/linux/drivers/net/ethernet/sfc/ef100_ethtool.h

## Purpose
`ef100_ethtool.h` declares the EF100 ethtool operation table for use by EF100 netdevice setup code.

## Important APIs and Data Structures
- `extern const struct ethtool_ops ef100_ethtool_ops;` is the file's single API and is defined in `ef100_ethtool.c`.

## Control Flow
There is no runtime control flow in this header. Including it allows `ef100_netdev.c` to assign the ethtool operation table during netdevice registration.

## Dependencies
Consumers need the kernel definition of `struct ethtool_ops` through include order. The header itself contains no include guard and no includes, matching its small declaration-only purpose.

## Integration Points
`ef100_netdev.c` includes this header and stores `&ef100_ethtool_ops` in `net_dev->ethtool_ops`. `ef100_ethtool.c` includes it to keep the definition consistent with the exported declaration.

## Risks
- If the ethtool table grows or becomes conditionally compiled, this minimal header must continue to match the actual definition.
- Like `ef100.h`, the lack of an include guard is low risk today but less robust if more declarations are added.

## Test and Build Signals
The relevant signal is successful compilation and linkage of `ef100_netdev.c` against the `ef100_ethtool_ops` symbol from `ef100_ethtool.c`. Runtime behavior is exercised through the ethtool table itself, not this header.
