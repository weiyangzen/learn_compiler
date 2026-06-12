# Research: sources/linux/sound/soc/qcom/usb_offload_utils.c

## Purpose

`usb_offload_utils.c` provides small shared helpers for Qualcomm machine drivers that need to attach or detach an ASoC USB offload jack on `USB_RX` links.

## Important APIs/Data Structures

- `qcom_snd_usb_offload_jack_setup()` validates the CPU DAI is `USB_RX`, calls `snd_soc_usb_setup_offload_jack()` once, and records setup state.
- `qcom_snd_usb_offload_jack_remove()` validates `USB_RX`, clears the component jack through `snd_soc_component_set_jack()`, and resets setup state.

## Control Flow

Machine-driver link init calls setup. If the jack has not been set up, the helper asks the codec component to create the USB offload jack. Link exit calls remove; if setup is active, the helper detaches the jack and clears the flag.

## Dependencies

The file depends on Q6AFE `USB_RX`, ASoC runtime DAI accessors, ASoC USB offload helpers, jack APIs, and module exports.

## Integration Points

`sm8250.c` uses these helpers for USB offload link init/exit. Other Qualcomm machine drivers can share the same optional helper contract.

## Risks

Calls on non-USB links return `-EINVAL`. The caller owns the `jack_setup` flag, so stale or shared flags can skip required setup or cause repeated removal attempts.

## Test/Build Signals

Build signals include exported GPL symbols when `CONFIG_SND_SOC_QCOM_OFFLOAD_UTILS` is enabled. Runtime signals are successful USB offload jack creation on `USB_RX` and jack detachment during link exit.
