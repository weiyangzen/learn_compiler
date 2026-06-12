# Research: sources/linux/drivers/pcmcia/sa1100_generic.c

## Purpose
Provides the SA11x0 platform driver that handles both generic GPIO/regulator CompactFlash sockets and legacy machine-specific PCMCIA initialization.

## Important APIs/data structures
Defines `sa11x0_cf_ops` with GPIO/regulator-backed low-level callbacks. Uses `soc_pcmcia_socket` GPIO fields, `soc_common_cf_socket_state()`, `soc_pcmcia_regulator_set()`, and legacy initializer table `sa11x0_pcmcia_legacy_hw_init`.

## Control flow
Probe dispatches by platform device ID. ID `-1` runs legacy machine init functions until one succeeds. Other IDs allocate a single socket, acquire its clock, install SA11xx timing ops, initialize the socket, and add it through `sa11xx_drv_pcmcia_add_one()`. Hardware init obtains reset, optional bus-enable, Vcc regulator, and status GPIOs. Removal tears down either the legacy socket array or the single generic socket.

## Dependencies
Depends on GPIO descriptor APIs, optional regulators, platform devices, clocks through the SA11xx base path, and `soc_common`/`sa11xx_base`.

## Integration points
Generic platform devices named `"sa11x0-pcmcia"` bind here. Legacy board files such as `sa1100_h3600.c` and Collie support are called through the initializer table.

## Risks
Optional Vcc regulator handling returns errors for missing optional regulator in this code path unless the regulator framework returns a null optional value as expected. Legacy and generic remove paths store different driver data shapes, so probe ID must match remove behavior.

## Test/build signals
Registered with `fs_initcall()`. Build depends on SA1100 platform configuration and optional legacy board configs. Runtime signals include GPIO/regulator acquisition, socket registration, and correct card detect/ready GPIO interpretation.
