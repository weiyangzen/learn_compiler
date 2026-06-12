# Research: sources/linux/drivers/pinctrl/pinctrl-digicolor.c

## Purpose
This driver supports the Conexant Digicolor general-purpose pin mapping block. It registers a pinctrl device for 144 pins, exposes mux functions for GPIO and three client selections, and registers a GPIO chip for the same pins.

## Important APIs/Data Structures
- `struct dc_pinmap` stores MMIO registers, device, pinctrl device/descriptor, generated pin names, gpiochip, and a spinlock.
- Register macros derive client-select, drive, output, and input offsets per eight-pin collection.
- `dc_functions` exposes `gpio`, `client_a`, `client_b`, and `client_c`.
- Pin descriptors and names are generated at probe as `GP_A0` through `GP_R7`.

## Control Flow
`dc_pinctrl_probe()` allocates state, maps the register resource, allocates and fills pin descriptors/names, creates a pinctrl descriptor, registers pinctrl, then calls `dc_gpiochip_add()`. Pinmux callbacks use `dc_client_sel()` to locate each pin's two-bit client-select field and write the selected function. GPIO request checks that the client selection is zero before allowing GPIO use. GPIO direction and value methods update drive and output registers under a spinlock and read input registers directly.

## Dependencies
- Platform MMIO, OF matching, gpiolib, pinctrl, pinmux, generic pinconf DT mapping, `pinctrl-utils`, and spinlocks.
- Compatible string is `cnxt,cx92755-pinctrl`.

## Integration Points
- Built in through `builtin_platform_driver`, not a loadable module registration macro.
- Device-tree pin nodes map via `pinconf_generic_dt_node_to_map_pin`, even though no pinconf operations are implemented.
- GPIO chip adds a pin range covering all 144 pins so pinctrl and gpiolib share numbering.

## Risks
- TODOs note missing GPIO interrupt support and pad configuration for pulls/drive strength.
- GPIO request only checks mux state; it does not set GPIO mode itself.
- Register access for mux writes is not protected by the GPIO spinlock.
- Client-select field packing crosses bytes for upper pins in a collection, making `dc_client_sel()` correctness important.

## Test/Build Signals
- Build signal is successful compilation with platform, OF, GPIO, and pinctrl enabled.
- Runtime validation should verify generated pin names, mux selection for all four functions, GPIO request rejection when muxed to clients, direction/value control, pin range registration, and built-in probe from the compatible node.
