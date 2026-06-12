# Research: sources/linux/sound/soc/qcom/usb_offload_utils.h

## Purpose

`usb_offload_utils.h` declares optional Qualcomm USB offload jack helpers and provides stubs when the helper module is not enabled.

## Important APIs/Data Structures

- `qcom_snd_usb_offload_jack_setup()` sets up an offload jack for a `USB_RX` runtime.
- `qcom_snd_usb_offload_jack_remove()` removes the offload jack for a `USB_RX` runtime.
- Stub implementations return `-ENODEV` when `CONFIG_SND_SOC_QCOM_OFFLOAD_UTILS` is disabled.

## Control Flow

The header uses `IS_ENABLED(CONFIG_SND_SOC_QCOM_OFFLOAD_UTILS)` to choose external declarations or inline stubs at compile time.

## Dependencies

It depends on ASoC runtime types from `<sound/soc.h>` and the config symbol controlling the optional utility implementation.

## Integration Points

Machine drivers can include this header unconditionally and still build when USB offload utility support is disabled.

## Risks

Callers must handle `-ENODEV` from stubs. A machine driver that treats USB offload as mandatory will fail link initialization when the config is disabled.

## Test/Build Signals

Build both enabled and disabled configurations. Enabled builds should link to `usb_offload_utils.c`; disabled builds should compile with inline stubs and return `-ENODEV` at runtime.
