# Research: sources/linux/sound/pci/rme32.c

## Purpose

`rme32.c` is an ALSA PCI driver for RME Digi32, Digi32/8, and Digi32 PRO cards. It exposes S/PDIF PCM on all models, ADAT PCM on Digi32/8, mixer controls for digital format/input/clock behavior, proc diagnostics, and an optional full-duplex emulation mode controlled by the `fullduplex` module parameter.

The hardware presents one shared 128 KiB audio buffer and one control/status register area. In normal mode the driver operates as half-duplex with direct I/O-memory PCM access. In full-duplex mode it uses ALSA's indirect PCM helper to stage playback and capture through system memory while sharing the hardware buffer.

## Important APIs and Data Structures

- Module parameters: `index`, `id`, `enable`, and `fullduplex`.
- `struct rme32` stores spinlock, IRQ, physical and mapped I/O base, cached write/read control registers, revision, active playback/capture substreams, frame-size logs, period sizes, full-duplex state, `struct snd_pcm_indirect` records, ALSA card/PCM objects, PCI device, and cached IEC958 stream control.
- Register constants define the single data buffer, control register, position/reset/IRQ-ack offsets, and bit fields in `RME32_WCR_*` and `RME32_RCR_*`.
- Hardware descriptions are split by interface and duplex mode: S/PDIF, ADAT, S/PDIF full-duplex, and ADAT full-duplex.
- PCM ops are split into half-duplex direct I/O-memory callbacks and full-duplex indirect callbacks.
- ALSA control entries include IEC958 default/stream/masks, `"Input Connector"`, `"Loopback Input"`, and `"Sample Clock Source"`.

## Control Flow

The PCI entry point is `snd_rme32_probe()`, which wraps `__snd_rme32_probe()` in `snd_card_free_on_error()`. The inner probe enforces the static card index, allocates a managed ALSA card, stores card and PCI pointers in `struct rme32`, enables full-duplex mode from the module parameter, calls `snd_rme32_create()`, fills card names based on the PCI device ID and revision, registers the card, and stores the card in PCI driver data.

`snd_rme32_create()` enables the PCI device, requests all regions, maps the MMIO range, requests a shared IRQ, reads the revision byte, creates the S/PDIF PCM device, optionally creates the ADAT PCM device, assigns either direct or full-duplex-indirect PCM ops, stops any active hardware, resets the DAC and buffer pointer, initializes `wcreg` to normal muted playback with a default input selection, creates ALSA controls, initializes proc output, and clears active substream pointers.

Open callbacks select S/PDIF or ADAT mode by clearing or setting `RME32_WCR_ADAT`, reject a second substream of the same direction, bind hardware constraints, and adjust available rates when an AutoSync capture rate is known. S/PDIF playback also activates the IEC958 stream control and copies the default IEC958 flags into `wcreg_spdif_stream`.

`hw_params` configures the hardware format and clocking under the spinlock. Playback accepts the external AutoSync rate if the receiver indicates one, otherwise programs the requested internal rate through `snd_rme32_playback_setrate()`. Capture temporarily enables AutoSync, programs format and nominal playback rate, validates the receiver-detected rate and ADAT/S/PDIF channel mode, then disables AutoSync for recording. Playback and capture period sizes must match in bytes if both sides are configured.

In half-duplex mode the PCM runtime points directly at `RME32_IO_DATA_BUFFER` and uses `snd_pcm_lib_mmap_iomem()` plus `copy_from_iter_toio()`, `copy_to_iter_fromio()`, and `memset_io()`. Pointers are the hardware byte position shifted by playback/capture frame log.

In full-duplex mode `prepare` initializes `struct snd_pcm_indirect` records. `trigger` records the initial hardware byte position for each direction and starts/stops the single hardware engine according to the combined `running` bitmap. Playback `ack` copies queued software data into the hardware buffer and reduces queue size by capture-ready bytes when capture is active; capture `ack` copies hardware data back to the ALSA buffer.

`snd_rme32_interrupt()` reads the control register, returns `IRQ_NONE` if the interrupt bit is absent, calls `snd_pcm_period_elapsed()` for any active capture and playback substreams, and acknowledges the IRQ through `RME32_IO_CONFIRM_ACTION_IRQ`.

## Dependencies

- Linux PCI, MMIO, and IRQ APIs: managed PCI enable/regions, `devm_ioremap()`, `devm_request_irq()`, shared IRQs, `readl()`, and `writel()`.
- ALSA core APIs: card allocation/registration, PCM device creation, hardware constraints, direct I/O-memory mmap, PCM copy/silence callbacks, `snd_pcm_indirect`, controls, IEC958 helpers, proc info, and init defaults.
- The driver relies on ALSA grouped trigger semantics through `snd_pcm_group_for_each_entry()` and `snd_pcm_trigger_done()`.
- Device IDs come from PCI ID headers for Xilinx/RME Digi32 variants.

## Integration Points

- Registers as a PCI driver through `module_pci_driver(rme32_driver)`.
- Creates `"Digi32 IEC958"` PCM device 0 with one playback and one capture stream.
- Creates `"Digi32 ADAT"` PCM device 1 only for Digi32/8 hardware; base Digi32 and Digi32 PRO do not expose ADAT PCM.
- Adds controls for digital output defaults and per-stream IEC958 settings; the stream control is inactive until S/PDIF playback is open.
- Adds mixer controls for input connector, loopback routing, and sample clock source.
- Adds `/proc/asound/.../rme32` diagnostics showing duplex mode, receiver type, format, input, sample-rate lock, output mode, clock source, professional/consumer format, and emphasis state.

## Risks

- Hardware has one shared buffer and one start bit. The full-duplex path depends on indirect-buffer accounting and correct queue-size adjustment to prevent playback/capture overlap.
- Period size equality is enforced in bytes across directions; mismatched frame formats or channel counts can fail with `-EBUSY`.
- Capture rate validation depends on receiver status bits and differs between CS8412 and CS8414 revisions. Incorrect revision handling can reject valid streams or allow invalid rates.
- `snd_rme32_put_clockmode_control()` mods the requested item by 3 even though four enum strings are exposed, which makes the fourth entry unreachable through that put path.
- IRQ handling calls `snd_pcm_period_elapsed()` for non-null substreams when the hardware IRQ bit is set; correctness depends on substream pointers being cleared before the hardware can generate stale interrupts.
- S/PDIF stream control is made active/inactive around playback open/close and must stay synchronized with `wcreg_spdif_stream` and actual `wcreg` bits.

## Test and Build Signals

- Build requires ALSA PCI sound support and `sound/pcm-indirect.h`.
- Probe tests should cover PCI enable, region request, MMIO mapping, shared IRQ request, revision detection, S/PDIF PCM creation, optional ADAT PCM creation, controls, proc node, and card registration.
- Runtime tests should verify half-duplex direct mmap/copy playback and capture, optional `fullduplex=1` playback/capture together, S/PDIF and ADAT open-mode rejection on unsupported models, AutoSync rate restriction, and period interrupt delivery.
- Control tests should cover IEC958 default/stream changes, input connector bounds per model, loopback mute/selection behavior, and sample clock mode changes.
- `/proc/asound/.../rme32` is a useful signal for receiver type, lock/rate decoding, output mode, and cached register state.
