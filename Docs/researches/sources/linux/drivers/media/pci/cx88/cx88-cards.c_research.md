# Research: sources/linux/drivers/media/pci/cx88/cx88-cards.c

## Purpose

This file is the cx88 board database and board-initialization engine. It maps PCI subsystem IDs and module parameters to `struct cx88_board` definitions, applies card-specific EEPROM interpretation and GPIO/tuner setup, provides tuner callback routing, handles PCI resource quirks, and creates the shared `cx88_core` object used by the cx88 video, audio, DVB, and Blackbird modules.

## Important APIs/Data Structures

- `cx88_boards[]` is the central table of supported cards, describing names, tuner/radio types, inputs, MPEG capabilities, transport parameters, GPIO behavior, and frontend counts.
- `cx88_subids[]` maps PCI subsystem vendor/device IDs to board numbers for autodetection.
- Module parameters `tuner[]`, `radio[]`, and `card[]` override autodetected board settings; `latency` and `disable_ir` alter PCI latency and infrared initialization.
- EEPROM helpers such as `leadtek_eeprom()`, `hauppauge_eeprom()`, and `gdi_eeprom()` parse board-specific data and update tuner, model, and metadata fields.
- Tuner callback helpers route reset, GPIO, and configuration commands for XC2028/XC3028/XC4000/XC5000 and board-specific tuner wiring.
- `cx88_core_create()` allocates and initializes `struct cx88_core`; `cx88_get_resources()` claims PCI BAR resources.
- `cx88_tuner_callback()` and `cx88_setup_xc3028()` are exported for other cx88 modules.

## Control Flow

- Core creation allocates `cx88_core`, initializes refcounting, names, locks, V4L2 device and control handlers, and requests PCI MMIO resources.
- Board selection first checks the `card[]` module parameter, then scans `cx88_subids[]`, and falls back to `CX88_BOARD_UNKNOWN` while printing the supported card list.
- After board selection, module parameters can override tuner and radio type. The code resets hardware, performs pre-I2C board setup, initializes I2C, instantiates tuner subdevices, applies post-I2C board setup, and optionally initializes IR.
- `cx88_card_setup_pre_i2c()` performs board-specific GPIO or reset work that must happen before I2C probing.
- `cx88_card_setup()` runs larger per-board configuration, including EEPROM parsing, tuner setup, subdevice configuration, transport setup, and special GPIO sequences.
- Tuner callbacks are invoked by tuner subdrivers to request board-specific reset, sleep, or firmware configuration actions.

## Dependencies

- The file depends on `cx88.h` for core structures, board constants, tuner/input macros, and helper declarations.
- It uses PCI resource APIs, V4L2 device/control/subdevice registration, I2C adapter/subdevice creation, tuner helpers, EEPROM helpers, and IR initialization hooks.
- Board setup refers to tuner and demodulator concepts used by the adjacent DVB and analog video paths, even when those implementations live elsewhere.
- The GPIO and register operations depend on cx88 register macros and board-specific constants from shared headers.

## Integration Points

- `cx88_core_get()` in `cx88-core.c` calls `cx88_core_create()` when no shared core exists for the PCI slot, so this file is the source of board identity for all cx88 functions.
- Analog video code consumes selected inputs, tuner type, TV norms, and V4L2 subdevices created here.
- DVB and Blackbird code use `core->boardnr`, MPEG capability fields, frontend count, GPIO setup, and tuner callbacks defined here.
- ALSA uses the shared core and board audio topology established by this file.
- Users can override detection with module parameters, which directly changes the board table entry copied into `core->board`.

## Risks

- The board table is large and highly hardware-specific. A wrong GPIO, tuner address, MPEG flag, or frontend count can break only one board variant and remain invisible in generic tests.
- Autodetection depends on PCI subsystem IDs; cards with reused IDs or missing IDs need correct module-parameter override handling.
- EEPROM parsing mutates runtime board fields. Incorrect parsing can override tuner type or model with invalid values.
- Pre-I2C and post-I2C setup ordering matters because some boards require GPIO resets before tuner probing, while others need subdevices present before configuration.
- Tuner callbacks are shared by multiple frontends and board families. A change intended for one tuner can alter reset or firmware behavior for another board.

## Test/Build Signals

- Build signal: compiling `cx88xx` validates this file together with `cx88-core.c`, I2C, TV audio, DSP, and input support.
- Probe signal: kernel logs should report subsystem ID, selected board name, whether selection was autodetected or from `card=`, and frontend count.
- Runtime signal: successful I2C subdevice creation, tuner attachment, IR initialization, and board-specific GPIO setup indicate correct integration.
- Manual test signal: module parameters `card=`, `tuner=`, `radio=`, `latency=`, and `disable_ir=` exercise override paths.
- Failure signal: unknown-board logs, missing tuner subdevices, or frontend attach failures often trace back to this file's board data or setup callbacks.
