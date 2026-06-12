# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_mdio.h

## Purpose
`ngbe_mdio.h` exposes ngbe MDIO/phylink initialization to the main driver.

## important APIs/data structures
The only declared API is `ngbe_mdio_init(struct wx *wx)`, which initializes PHY bus access and creates the phylink instance.

## control flow
The header has no runtime logic. It supports the probe path in `ngbe_main.c`.

## Dependencies
Consumers need `struct wx`. The implementation depends on Linux MDIO/PHY/phylink infrastructure.

## integration points
`ngbe_main.c` calls this function after interrupt scheme initialization and before netdevice registration.

## Risks
Prototype drift would break the ngbe build. Since phylink state is required by open/close paths, failure from this API blocks probe.

## test/build signals
Successful ngbe compilation validates the declaration. Runtime validation is successful probe through `ngbe_mdio_init()` and later phylink connection on open.
