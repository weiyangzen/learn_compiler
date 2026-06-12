# Research: sources/linux/drivers/soc/aspeed/aspeed-uart-routing.c

## Purpose
Provides sysfs controls for ASPEED UART routing muxes, allowing runtime selection of RX routing paths among UART controllers and I/O pins.

## Important APIs/data structures
`struct aspeed_uart_routing` stores the syscon regmap and selected attribute group. `struct aspeed_uart_routing_selector` embeds a device attribute plus register, mask, shift, and option strings. Static selector tables define AST2400/AST2500 and AST2600 routing options.

## Control flow
Probe obtains the parent syscon regmap, picks the attribute group from OF match data, creates sysfs attributes, stores driver data, and logs load. A show callback reads the register field and prints all options with the current one bracketed. A store callback matches the input string to an option index and updates the register field with `regmap_update_bits()`. Remove deletes the sysfs group.

## Dependencies
Depends on platform/OF, syscon/regmap, sysfs device attributes, and ASPEED LPC register layout definitions for HICR9/HICRA.

## Integration points
Binds to `aspeed,ast2400-uart-routing`, `aspeed,ast2500-uart-routing`, and `aspeed,ast2600-uart-routing` nodes. Userspace configures routes via per-selector sysfs files such as `io1`, `uart1`, or `uart10`.

## Risks
Sysfs writes directly modify shared LPC routing registers and can disrupt consoles or host/BMC serial paths. Option arrays include reserved strings, so userspace can select hardware-reserved states where exposed. Probe creates sysfs files before setting driver data, creating a small theoretical race with immediate attribute access.

## Test/build signals
Build requires `CONFIG_ASPEED_UART_ROUTING`. Runtime tests include reading each sysfs attribute, writing every valid option, rejecting invalid strings, and verifying serial routing behavior on AST2500 and AST2600 layouts.
