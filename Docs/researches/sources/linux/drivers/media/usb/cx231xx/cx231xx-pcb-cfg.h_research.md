# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-pcb-cfg.h

## Purpose

`cx231xx-pcb-cfg.h` declares the PCB configuration contract used by the cx231xx driver. It defines USB vendor request IDs, byte-enable masks, board configuration bit masks, mode/source flags, USB interface mapping structures, scenario indexes, and the `initialize_cx231xx()` prototype.

## Important APIs and Data Structures

- `enum VENDOR_REQUEST_TYPE` defines USB vendor requests for I2C, GPIO, GPIE, register access, and extended compatibility descriptor reads.
- `enum BYTE_ENABLE_MASK` defines one-, two-, three-, and four-byte register access masks used by core control transfers.
- Bit masks and values such as `SPEED_MASK`, `TS_MASK`, `EAVP_MASK`, `ATM_MASK`, `PWR_SEL_MASK`, `BUSPOWER_MASK`, and `SELFPOWER_MASK` decode the board configuration register.
- Mode flags `MOD_DIGITAL`, `MOD_ANALOG`, `MOD_DIF`, `MOD_EXTERNAL`, and `CAP_ALL_MOD` describe supported functional blocks.
- Source flags `SOURCE_DIGITAL`, `SOURCE_ANALOG`, `SOURCE_DIF`, `SOURCE_EXTERNAL`, `SOURCE_TS_BDA`, `SOURCE_TS_ENCODE`, and `SOURCE_TS_EXTERNAL` describe TS and analog source routing.
- `struct INTERFACE_INFO` maps logical endpoints/interfaces for interrupt, TS1, TS2, audio, video, VANC, HANC, and IR.
- `struct CONFIG_INFO` wraps a USB configuration index plus interface mapping.
- `struct pcb_config` is the full selected scenario description copied into `struct cx231xx`.
- `enum INDEX_PCB_CONFIG` names supported PCB scenario indexes for self-powered and bus-powered layouts.

## Control Flow

This header contains declarations and constants only. Runtime control flow comes from `initialize_cx231xx()` in `cx231xx-pcb-cfg.c`, which reads board configuration bits, selects an `INDEX_PCB_CONFIG`, and fills `dev->current_pcb_config`. Core code then reads the selected `struct pcb_config` to configure USB alternate settings and source paths.

## Dependencies

The header includes Linux init and module headers, forward-declares `struct cx231xx`, and depends on Linux integer types. It is consumed by cx231xx core, PCB configuration, and other driver files through `cx231xx.h`.

## Integration Points

- USB vendor request IDs are used directly by `cx231xx-core.c` for I2C, GPIO, and register control transfers.
- Byte-enable masks are used by `cx231xx_read_ctrl_reg()` and `cx231xx_write_ctrl_reg()`.
- PCB mode/source/interface data is populated by `cx231xx-pcb-cfg.c` and consumed by core alternate setting code, DVB setup, analog setup, and endpoint routing logic.
- Scenario constants define the contract between board configuration register decoding and the static scenario table.

## Risks

- Typographical names such as `ENABLE_TWE_BYTE` and `enum USB_POWE_TYPE` are part of the internal API; renaming them would require coordinated edits across users.
- `NOT_SUPPORTED` is `0xFF` in fields typed as `u8`. Code that adds offsets or treats it as a signed negative sentinel can misbehave if not explicit.
- `TS1_EXT_CLOCK` aliases `TS1_TS2_PORT`, so context determines whether the same bit pattern means a dual TS input or an external clock selector.
- The enum declares more bus-powered scenario indexes than the static table in `cx231xx-pcb-cfg.c` currently initializes, so consumers should not assume every enum value has a corresponding table record.

## Test and Build Signals

- Build signal is successful compilation of all cx231xx files that include the header and use these constants.
- Static validation should check that every `INDEX_*` used in C files maps to an initialized table entry.
- Runtime validation should confirm that decoded interface indexes produce valid USB alternate setting calls for both high-speed and full-speed configurations.
