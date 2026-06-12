# Research: sources/linux/drivers/media/pci/ivtv/ivtv-gpio.c

## Purpose
`ivtv-gpio.c` implements GPIO-backed board controls and exposes them as a V4L2 subdevice. It initializes GPIO direction/output values from the selected card descriptor, supports IR and tuner reset pulses, controls GPIO audio mute/mode/frequency/input routing, controls GPIO video input routing, reports GPIO status, and registers an audio mute control.

## Important APIs/Data Structures
- GPIO register offsets `IVTV_REG_GPIO_IN`, `IVTV_REG_GPIO_OUT`, and `IVTV_REG_GPIO_DIR` are used through `read_reg()`/`write_reg()`.
- `ivtv_gpio_init(struct ivtv *itv)` initializes GPIO pins, creates `itv->sd_gpio`, attaches `itv->hdl_gpio`, creates `V4L2_CID_AUDIO_MUTE`, and registers the subdevice.
- `ivtv_reset_ir_gpio(struct ivtv *itv)` toggles PVR-150 GPIO lines for IR reset.
- `ivtv_reset_tuner_gpio(void *dev, int component, int cmd, int value)` handles `XC2028_TUNER_RESET` by toggling the card's XCeive reset pin.
- Subdevice ops implement `s_clock_freq`, `g_tuner`, `s_tuner`, `s_radio`, audio routing, video routing, control setting, and status logging.
- The GPIO behavior is driven by GPIO mask/value structs inside `itv->card`.

## Control Flow
Probe calls `ivtv_gpio_init()` after MMIO mapping and before I2C activation. If neither `gpio_init.direction` nor an XCeive pin is present, initialization returns without registering a subdevice. Otherwise it writes initial output and direction registers, initializes a V4L2 subdev with `grp_id = IVTV_HW_GPIO`, creates the mute control, sets it up, and registers the subdevice. Later, routing and tuner/audio operations reach the subdevice through V4L2 calls, where each operation chooses a data value from the card descriptor and writes `(current_out & ~mask) | (data & mask)` when a mask exists.

## Dependencies
The file depends on `ivtv-driver.h`, `ivtv-cards.h`, `ivtv-gpio.h`, XC2028 reset constants, V4L2 controls, and tuner definitions. It relies on card table GPIO descriptors being correct and on MMIO register access macros from `ivtv-driver.h`.

## Integration Points
- `ivtv-driver.c` initializes GPIO during probe and exports `ivtv_reset_ir_gpio`/`ivtv_reset_tuner_gpio`.
- `ivtv-i2c.c` treats GPIO as a non-I2C hardware bit and may register tuner reset callbacks.
- Routing, controls, and fileops call V4L2 subdevice operations that may hit this GPIO subdevice.
- Card descriptors in `ivtv-cards.c` define all GPIO masks, reset pins, and initial values.

## Risks
GPIO programming is board-specific; wrong masks or initial values can break audio/video routing or hold chips in reset. `ivtv_reset_tuner_gpio()` assumes the `dev` pointer is an `i2c_algo_bit_data` with `data = itv`. The status helper reads hardware registers directly and assumes MMIO is alive. Subdevice routing accepts only compact input indices, so callers must map card inputs correctly before invoking it.

## Test/Build Signals
Build validates subdev op signatures and V4L2 control setup. Runtime signals include probe logs for initial GPIO state, registered GPIO subdevice presence, working mute/routing/tuner mode changes, correct XCeive reset during tuner setup, and log-status output showing expected DIR/OUT/IN values.
