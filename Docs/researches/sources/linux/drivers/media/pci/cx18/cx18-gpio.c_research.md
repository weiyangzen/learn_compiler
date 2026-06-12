# Research: sources/linux/drivers/media/pci/cx18/cx18-gpio.c

## Purpose
This file implements GPIO initialization and logical V4L2 subdevices for board-specific audio muxing and reset control. It also provides the XCeive tuner reset callback used by XC2028/3028 tuner drivers.

## Important APIs/Data Structures
Public functions are `cx18_gpio_init()`, `cx18_gpio_register()`, and `cx18_reset_tuner_gpio()`. Static subdevice operation sets implement `gpio-mux` (`log_status`, `s_radio`, `s_std`, `s_routing`) and `gpio-reset-ctrl` (`log_status`, `reset`). Helpers maintain `cx->gpio_dir` and `cx->gpio_val`.

## Control Flow
GPIO init copies card defaults, forces the XCeive reset pin high/output for XC2028 tuners, and writes direction/output registers. Registering a GPIO subdevice selects mux or reset ops, initializes a V4L2 subdevice, sets `grp_id`, and registers it. Mux ops update card-defined audio select bits. Reset ops assert/deassert I2C slave, IR, or XCeive reset lines with configured delays. The tuner callback dispatches XC2028 reset requests through the reset controller subdevice.

## Dependencies
It depends on `cx18-driver.h`, `cx18-io.h`, `cx18-cards.h`, `cx18-gpio.h`, and `xc2028.h`. It uses card GPIO descriptors and `gpio_lock` from `struct cx18`.

## Integration Points
Probe calls `cx18_gpio_init()` before I2C probing and registers reset/mux subdevices according to `hw_all`. I2C init invokes the reset controller. Audio/video/radio paths call subdevice ops to alter board routing.

## Risks
GPIO masks are board-specific and can reset or route unrelated chips if wrong. The code assumes active-high and active-low masks do not overlap. Some board entries are documented guesses, so muxing may be unreliable on those cards.

## Test/Build Signals
Build validates subdevice op signatures and XC2028 callback types. Runtime signs include GPIO status logs, successful I2C chip detection after reset, working line/radio audio routing, and tuner firmware resets when requested.
