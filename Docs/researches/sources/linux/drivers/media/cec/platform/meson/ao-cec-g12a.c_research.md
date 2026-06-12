# Research: sources/linux/drivers/media/cec/platform/meson/ao-cec-g12a.c

## Purpose
This file implements the Amlogic Meson AO CEC G12A/SM1 platform CEC controller driver. It registers a Linux CEC adapter, maps the AO CECB register block through regmap, creates an internal dual-divider CEC clock, and bridges HDMI connector notification to the CEC framework.

## Important APIs/Data Structures
The central state is `struct meson_ao_cec_g12a_device`, holding the platform device, main register regmap, indirect CEC-core regmap, clock handles, notifier, adapter, spinlock, and receive message buffer. `struct meson_ao_cec_g12a_data` carries SoC-specific setup, notably `ctrl2_setup` for SM1. Adapter callbacks are `meson_ao_cec_g12a_adap_enable`, `meson_ao_cec_g12a_set_log_addr`, and `meson_ao_cec_g12a_transmit`. The file also defines `struct meson_ao_cec_g12a_dualdiv_clk` with `clk_ops` for the generated 32.768 kHz CEC core clock.

## Control Flow
Probe parses the HDMI phandle, allocates the CEC adapter, maps MMIO, initializes two regmaps, requests a threaded IRQ, gets the oscillator clock, registers the dual-divider clock, enables it, registers the notifier and CEC adapter, then leaves hardware reset asserted. Adapter enable resets and configures filter/sysclk/gated-clock bits, optionally programs `CECB_CTRL2`, and unmasks interrupts. Transmit checks RX lock and TX busy, writes TX bytes/count, and sets SEND/type according to signal-free-time. The IRQ thread clears status, reports TX done/NACK/arbitration/error results, receives EOM data, and unlocks buffers on follower errors.

## Dependencies
It depends on platform device probing, OF match data, regmap, clock framework, reset helpers, threaded IRQs, `media/cec.h`, and `cec-notifier`. It uses indirect CEC register access via `CECB_RW_REG` wrapped as a regmap bus.

## Integration Points
It matches `amlogic,meson-g12a-ao-cec` and `amlogic,meson-sm1-ao-cec`, registers adapter name `meson_g12a_ao_cec`, and advertises `CEC_CAP_DEFAULTS | CEC_CAP_CONNECTOR_INFO`. It integrates with the HDMI device through `cec_notifier_parse_hdmi_phandle` and `cec_notifier_cec_adap_register`.

## Risks
The indirect CEC regmap relies on polling `CECB_RW_BUS_BUSY`; timeout or stale bus state can abort reads. Error paths must unregister notifiers, clocks, and adapters in the right order. RX length is capped, but transport integrity depends on correct `CECB_LOCK_BUF` handling. The dual-divider clock calculation and fixed divisors are hardware-sensitive.

## Test/Build Signals
Build coverage comes from the Meson CEC platform driver configuration that compiles this file with CEC core, regmap, OF, clock, and notifier support. Runtime signals include successful adapter registration, IRQ activity, correct logical-address ACKs, `cec-ctl` transmit/receive behavior, and no probe failures for `oscin`, MMIO, IRQ, or HDMI phandle resources.
