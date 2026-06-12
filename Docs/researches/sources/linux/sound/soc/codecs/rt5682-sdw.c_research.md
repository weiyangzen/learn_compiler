# Research: sources/linux/sound/soc/codecs/rt5682-sdw.c

## Purpose

`rt5682-sdw.c` is the SoundWire bus driver variant for the Realtek RT5682 ASoC codec. It binds an `sdw_slave`, creates both the native SoundWire regmap and an indirect 16-bit codec regmap, registers the shared RT5682 component driver, and exposes AIF1, AIF2, and SoundWire DAIs. The file owns SoundWire enumeration, port setup, bus-clock programming, interrupt dispatch, and runtime/system PM for the SoundWire transport.

## Important APIs and data structures

- `rt5682_sdw_read()` and `rt5682_sdw_write()` implement indirect codec register access through SoundWire control registers `0x3000`, `0x3001`, `0x3004`, `0x3005`, and `0x3008`.
- `rt5682_sdw_indirect_regmap` exposes the normal 16-bit RT5682 codec register space over that indirect access path, using `rt5682_reg`, `rt5682_volatile_register()`, and `rt5682_readable_register()` from the shared driver.
- `rt5682_sdw_regmap` is the direct 32-bit-address, 8-bit-value SoundWire control regmap for the bus-facing command/status registers.
- `rt5682_sdw_ops` handles SoundWire PCM stream lifecycle: `set_stream`, `hw_params`, `hw_free`, and `shutdown`.
- `rt5682_dai[]` registers three DAI endpoints: `rt5682-aif1`, `rt5682-aif2`, and `rt5682-sdw`. The first two reuse shared `rt5682_aif1_dai_ops` and `rt5682_aif2_dai_ops`; the SoundWire DAI uses local `rt5682_sdw_ops`.
- `rt5682_slave_ops` connects the SoundWire core to `read_prop`, `interrupt_callback`, `update_status`, and `bus_config`.
- `rt5682_sdw_driver` is the module-level `sdw_driver` with probe/remove callbacks, PM ops, slave ops, and the SoundWire device id table.

## Control flow

Probe starts in `rt5682_sdw_probe()`, creates the direct SoundWire regmap with `devm_regmap_init_sdw()`, then calls `rt5682_sdw_init()`. Initialization allocates `struct rt5682_priv`, records `slave`, `sdw_regmap`, and `is_sdw`, creates the indirect codec regmap, requests optional LDO1 GPIO support through `rt5682_get_ldo1()`, puts both regmaps into cache-only mode, initializes locks/work, registers the shared component with the local DAI list, and enables autosuspended runtime PM without immediately marking the device active.

Hardware setup is intentionally deferred until SoundWire enumeration. `rt5682_update_status()` clears `hw_init` on unattach, and calls `rt5682_io_init()` only when the slave reports `SDW_SLAVE_ATTACHED` and initialization is not already complete. `rt5682_io_init()` enables regmap I/O, handles first versus reinitialization cache behavior, marks runtime PM active on first attach, polls `RT5682_DEVICE_ID` for `DEVICE_ID`, runs `rt5682_calibrate()`, applies the shared patch list on first initialization, programs analog, charge-pump, PLL2, SoundWire clock, combo-jack, SAR, and interrupt registers, schedules delayed jack detection, and marks `hw_init` plus `first_hw_init`.

PCM setup for the SoundWire DAI enters `rt5682_sdw_hw_params()`. It obtains the `sdw_stream_runtime` installed by `rt5682_set_sdw_stream()`, converts ALSA parameters with `snd_sdw_params_to_config()`, selects port 1 for playback and port 2 for capture, adds the slave to the SoundWire stream, maps supported sample rates to `RT5682_SDW_REF_CLK` fields, and chooses DAC/ADC OSR based on rate. `rt5682_sdw_hw_free()` removes the slave from the stream, and shutdown clears per-substream DMA data.

SoundWire property publication in `rt5682_read_prop()` declares implementation-defined, bus-clash, and parity interrupts; disables paging; advertises source port bitmap `0x4` and sink port bitmap `0x2`; allocates full data-port properties with simple channel preparation; sets clock-stop timeout; and marks the slave wake capable. Bus configuration copies `sdw_bus_params` into private state and writes clock-frequency selector values to direct SoundWire registers `0xe0` and `0xf0`.

Interrupt handling is short and deferred. `rt5682_interrupt_callback()` checks implementation-defined control-port bit `0x4`, guards it with `disable_irq_lock`, and schedules `rt5682_jack_detect_work` unless interrupts are disabled for suspend.

PM splits common suspend from system-suspend behavior. `rt5682_dev_suspend()` cancels jack work and marks both regmaps cache-only/dirty when hardware was initialized. `rt5682_dev_system_suspend()` first blocks new implementation-defined interrupts through `SDW_SCP_INTMASK1`, then calls the common suspend path. `rt5682_dev_resume()` re-enables interrupts when appropriate, waits for reinitialization if the slave detached, disables cache-only mode, and syncs the indirect codec regmap.

## Dependencies

This file depends on Linux SoundWire APIs (`sdw_slave`, `sdw_stream_add_slave()`, `sdw_update_no_pm()`, `sdw_write_no_pm()`), ASoC component/DAI APIs, regmap, runtime PM, delayed work, and ALSA PCM parameter helpers. It includes and relies heavily on `rt5682.h` for register definitions, private state, exported shared component data, DAI ops, patch/calibration/jack helpers, and register readability/volatility callbacks.

## Integration points

- The SoundWire driver registers the shared `rt5682_soc_component_dev`, so DAPM, controls, jack callbacks, PLL/sysclk handling, and AIF1/AIF2 behavior come from `rt5682.c`.
- The indirect regmap makes the shared component logic unaware of whether codec register access is I2C/SPI-like or SoundWire indirect.
- The SoundWire DAI is tied into the shared DAPM graph through the `"SDW Playback"` and `"SDW Capture"` stream names used by `SDWRX` and `SDWTX` widgets in `rt5682.c`.
- Jack detection work is implemented in the shared file, but SoundWire-specific interrupt and PM paths schedule and suppress it.
- Device matching is via `SDW_SLAVE_ENTRY_EXT(0x025d, 0x5682, 0x2, 0, 0)`.

## Risks

- The indirect read/write helpers do not propagate `regmap_write()` or `regmap_read()` failures, so lower-level transport errors can appear as successful accesses with stale or invalid values.
- `rt5682_sdw_hw_params()` adds the slave to a stream before validating the sample rate; an unsupported rate returns `-EINVAL` without explicitly removing the slave in that error path.
- Initialization depends on the device id becoming readable within ten 30 ms polling attempts. Slow attach or bus issues surface as `-ENODEV`.
- Suspend/resume depends on `disable_irq_lock`, `disable_irq`, and SoundWire parent runtime state to avoid jack-work races; regressions here can lose wake/jack events or schedule work while the link is unavailable.
- The bus clock selector only accepts a fixed list of half data-rate frequencies. New SoundWire clock rates require extending `rt5682_clock_config()`.

## Test and build signals

- Build coverage should include `CONFIG_SND_SOC_RT5682_SDW` or equivalent SoundWire codec configuration so this module, shared `rt5682.c`, and `rt5682.h` compile together.
- Probe-time logs should show successful SoundWire regmap allocation, valid `RT5682_DEVICE_ID == 0x6530`, completed `rt5682_io_init`, and no patch/calibration warnings.
- Runtime audio tests should exercise playback and capture over the SoundWire DAI at supported rates from 8 kHz through 192 kHz, with `hw_free` confirming stream cleanup.
- PM tests should cover runtime suspend/resume, system suspend/resume, detach/reattach with `slave->unattach_request`, and jack/button interrupt wake behavior.
- Negative tests should check unsupported sample rates, invalid SoundWire bus clock frequencies, missing stream runtime data, and failed slave initialization.
