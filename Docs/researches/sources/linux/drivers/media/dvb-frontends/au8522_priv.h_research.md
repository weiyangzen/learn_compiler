# Research: sources/linux/drivers/media/dvb-frontends/au8522_priv.h

## Purpose
`au8522_priv.h` is the private shared header for the AU8522 hybrid demodulator/decoder implementation. It defines common state, operating modes, helper prototypes, pad metadata, and a large register/value map used by both digital demodulation and analog decoder code.

## Important APIs/Data Structures
- `AU8522_ANALOG_MODE`, `AU8522_DIGITAL_MODE`, and `AU8522_SUSPEND_MODE` classify the chip's current operating mode.
- `enum au8522_pads` defines IF input, video output, and audio output media-controller pads when media-controller support is enabled.
- `struct au8522_state` is the central shared object containing the I2C client/adapter, `tuner_i2c_props`, hybrid sharing list node, copied `struct au8522_config`, `struct dvb_frontend`, digital tuning/status/LED fields, and analog V4L2 subdevice/control/media state.
- Helper prototypes cover shared register access, lifecycle, I2C gate control, and LED control: `au8522_writereg()`, `au8522_readreg()`, `au8522_init()`, `au8522_sleep()`, `au8522_get_state()`, `au8522_release_state()`, `au8522_i2c_gate_ctrl()`, `au8522_analog_i2c_gate_ctrl()`, and `au8522_led_ctrl()`.
- The macro set names digital demodulator, I2C bridge, GPIO, audio, VBI, and TV decoder registers plus mode-specific constants.

## Control Flow
The header has no executable control flow, but it shapes control flow in both AU8522 consumers. Digital attach code receives a shared `au8522_state`, sets `operational_mode`, installs DVB ops, and uses the helper prototypes for I2C and LED actions. Analog decoder code uses the same state fields for V4L2 subdevice setup, controls, media pads, and register programming. Register macros provide readable symbolic addresses for scripts and per-mode setup sequences.

## Dependencies
It includes Linux kernel, slab, delay, video4linux, I2C, DVB frontend, V4L2 device/control/media-controller, `au8522.h`, and `tuner-i2c.h`. Because it embeds both DVB and V4L2 objects in `struct au8522_state`, compile-time users must have the relevant media headers available. `CONFIG_MEDIA_CONTROLLER` conditionally adds `struct media_pad pads[]`.

## Integration Points
`au8522_dig.c` uses this header for state layout, register helpers, mode constants, and LED/I2C gate integration. The analog decoder source uses the same state and TV decoder register definitions. Board integration passes `struct au8522_config` through public attach, while this private header coordinates the internal sharing and mixed analog/digital ownership model.

## Risks
The private state mixes digital frontend, analog V4L2, shared tuner I2C, LED, and media-controller fields, so lifecycle bugs can affect both operating modes. Register macro duplication or wrong mode-specific constants can silently misprogram hardware. The header contains many raw constants with limited type safety and no namespace beyond macro names. Changes to `struct au8522_state` can break source files that allocate, share, or cast the state.

## Test/Build Signals
Useful signals are full media driver builds with both AU8522 digital and analog pieces enabled, plus builds with and without `CONFIG_MEDIA_CONTROLLER`. Runtime validation should cover shared state reuse across analog and digital attaches, I2C gate operation in both paths, mode transitions through init/sleep, and LED operations using `config.led_cfg`.
