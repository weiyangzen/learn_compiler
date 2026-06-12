# Research: sources/linux/drivers/media/dvb-frontends/sp2.h

## Purpose
`sp2.h` is the public interface for the CIMaX SP2/SP2HF CI driver. It defines the board-provided configuration and declares the EN50221 callback functions implemented in `sp2.c`.

## Important APIs and Data Structures
- `struct sp2_config` carries the DVB adapter to attach to, a board-specific `ci_control` callback pointer, and a private pointer returned to that callback.
- The declared functions mirror DVB CA EN50221 operations: attribute memory read/write, CAM control read/write, slot reset, slot shutdown, transport-stream enable, and slot-status polling.
- The documented I2C addresses are `0x40` for port 0 and `0x41` for port 1; address binding itself is handled by the I2C device registration rather than this header.

## Control Flow
Board code creates an I2C client for `"sp2"` and supplies `struct sp2_config` as platform data. During probe, `sp2.c` copies these fields into private state and assigns the declared functions into `struct dvb_ca_en50221`. After registration, the DVB CA core calls these callbacks to access CAM attribute memory, CAM I/O registers, reset the slot, enable TS routing, and poll CAM insertion state.

## Dependencies
The header depends on `<media/dvb_ca_en50221.h>` for `struct dvb_ca_en50221`, `struct dvb_adapter`, CA poll constants, and callback type compatibility. It intentionally does not include private register bits; those are confined to `sp2_priv.h`.

## Integration Points
The primary integration point is board/platform data. `dvb_adap` links the CI slot to the owning DVB adapter, while `ci_control` and `priv` link the generic SP2 register driver to device-specific CAM bus mechanics implemented by the parent card driver.

## Risks
- `ci_control` is typed as `void *`, so the required callback signature is not enforced by the compiler at the public interface.
- The header declares callback functions directly even though most consumers should not call them manually; they are meant to be installed into EN50221 ops by `sp2.c`.
- There is no Kconfig-disabled attach stub in this header because SP2 binds as an I2C driver rather than through an explicit attach function.

## Test and Build Signals
Compile tests should ensure board drivers including `sp2.h` can construct `struct sp2_config` and that `sp2.c` callback definitions match these declarations. Runtime integration should confirm platform data is present, `dvb_ca_en50221_init()` receives the adapter from `sp2_config`, and the board-specific `ci_control` implementation is invoked for all four CAM memory/control accessors.
