# Research: sources/linux/drivers/usb/misc/brcmstb-usb-pinmap.c

## Purpose
This file implements the Broadcom STB USB pinmap platform driver. It maps USB override-register bits to GPIO pins so board-specific USB functions can be mirrored between hardware override registers and external pins.

## Important APIs/data structures
The central state is `struct brcmstb_usb_pinmap_data`, which holds the MMIO register base and arrays of input and output pin descriptors. `struct in_pin` stores GPIO input metadata, enable/value masks, and a back pointer to the driver state. `struct out_pin` stores GPIO output metadata plus masks for enable, value, changed status, and changed-status clear.

Important helpers include `pinmap_set()`, `pinmap_unset()`, `sync_in_pin()`, `sync_all_pins()`, `parse_pins()`, and the two interrupt handlers `brcmstb_usb_pinmap_ovr_isr()` and `brcmstb_usb_pinmap_gpio_isr()`.

## Control flow
`brcmstb_usb_pinmap_init()` registers a platform driver through `platform_driver_probe()`, so probing is init-time only. Probe reads the device-tree string counts for `brcm,in-functions` and `brcm,out-functions`, maps one MMIO resource, allocates a single state block containing the variable-size pin arrays, parses GPIOs and masks, then synchronizes all pins.

Input pins are synchronized from GPIO state into the register value mask and enabled. Output pins are enabled, their changed state is cleared, and the current register value is pushed to the GPIO. If output pins exist, probe requests the platform IRQ for override-register change notifications. Each input GPIO also gets a shared rising/falling IRQ so GPIO changes update the register bit.

## Dependencies
The driver depends on platform-device, OF property parsing, GPIO consumer APIs, MMIO accessors, managed resource allocation, and IRQ registration. Device-tree bindings must provide the compatible string `brcm,usb-pinmap`, an MMIO resource, GPIO descriptors named `in` and `out`, function-string arrays, and matching mask arrays.

## Integration points
The file integrates with the platform bus via compatible `brcm,usb-pinmap`. It integrates with board GPIO controllers through `devm_gpiod_get_index()` and with the USB/controller-specific override register block through `devm_ioremap()`. Runtime behavior is entirely interrupt driven after probe.

## Risks
The input and output mask arrays must be correctly sized and ordered; malformed device tree data causes probe failure or incorrect pin mapping. The output parser has an error path that references `pin->name` while parsing output GPIOs, which can make diagnostics misleading. Register updates use read-modify-write without a separate lock, so correctness assumes the hardware register is owned by this driver or tolerates concurrent bit updates. Output interrupt handling rereads the register per pin and relies on correct changed/clear masks.

## Test/build signals
Build coverage comes from the platform driver, OF match table, and `module_init()`. Runtime signals include successful probe logging, correct GPIO acquisition, IRQ registration for output and input paths, register bits following input GPIO transitions, output GPIOs following override changed bits, and clean failure on missing DT properties or resources.
