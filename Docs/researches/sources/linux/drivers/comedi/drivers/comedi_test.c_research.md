# Research: sources/linux/drivers/comedi/drivers/comedi_test.c

## Purpose
`comedi_test.c` is a synthetic Comedi driver that generates deterministic fake analog waveforms and loopback-style digital behavior without real hardware. It exists primarily for exercising Comedi command paths, timing, buffering, and applications in environments without DAQ boards.

## Important APIs/data structures
- `struct waveform_private`: holds AI/AO timers, waveform amplitude/period, derived scan/convert periods, loopback sample storage, and timer-enable flags.
- Waveform generators: `fake_sawtooth()`, `fake_squarewave()`, `fake_flatline()`, `fake_waveform()`.
- AI command path: `waveform_ai_timer()`, `waveform_ai_cmdtest()`, `waveform_ai_cmd()`, `waveform_ai_cancel()`, `waveform_ai_insn_read()`, `waveform_ai_insn_config()`.
- AO command path: `waveform_ao_timer()`, `waveform_ao_inttrig_start()`, `waveform_ao_cmdtest()`, `waveform_ao_cmd()`, `waveform_ao_cancel()`, `waveform_ao_insn_write()`, `waveform_ao_insn_config()`.
- DIO model: `waveform_dio_insn_bits()` and `waveform_dio_insn_config()`.
- Lifecycle: `waveform_common_attach()`, `waveform_attach()`, `waveform_auto_attach()`, `comedi_test_init()`, `comedi_test_exit()`.

## Control flow
- Module init registers the Comedi driver. Unless `noauto=1`, it also creates a synthetic device node/class device and auto-configures one instance immediately.
- `waveform_common_attach()` allocates private state, stores amplitude/period, allocates three subdevices (AI, AO, DIO), initializes loopback AO defaults to midscale, and sets up AI/AO kernel timers.
- AI command validation allows timer- or follow-based pacing. `waveform_ai_cmd()` translates nanoseconds to microseconds, computes the first conversion time, derives waveform phase, and arms the AI timer. `waveform_ai_timer()` emits samples into the Comedi buffer until current time catches up, advances waveform phase, reschedules itself, or signals end-of-acquisition/overrun.
- AO command validation accepts internal-trigger start plus timer-based scan pacing. `waveform_ao_cmd()` stores the scan period and installs `waveform_ao_inttrig_start()` as the deferred start hook. The AO timer discards stale buffered scans, applies the last available scan to loopback storage, and reports underrun or end-of-acquisition conditions.
- Immediate AI reads return the current AO loopback value for the requested channel; immediate AO writes update the loopback array.
- DIO behavior models paired open-collector wires between channels `0..15` and `16..31`, so readback depends on both direction and output state.

## Dependencies
- Core Comedi async command infrastructure, timing helpers, buffer accounting, and DIO configuration helpers.
- Linux timer, ktime, jiffies, class/device, and module infrastructure.
- 64-bit division helpers from `asm/div64.h` for waveform arithmetic.

## Integration points
- Serves as a software-only Comedi device for userspace applications, test harnesses, and command-path validation.
- Supports both manual attach via config options and module-driven auto-configuration through a synthetic class device.
- Exposes command timing constraint queries through `INSN_CONFIG_GET_CMD_TIMING_CONSTRAINTS`, which is useful for userspace tooling that wants realistic timing negotiation behavior.

## Risks
- Timing is jiffy/timer based, so it is intentionally approximate and not suitable as a hard real-time reference.
- The source explicitly rejects `CMDF_PRIORITY`, so RT-priority command execution is unsupported.
- AI immediate reads are loopback-based rather than sampled waveform reads, which is semantically different from the buffered AI command path.
- AO command mode may drop intermediate scans by design to keep up with elapsed time, which is correct for this simulator but may not match hardware expectations.

## Test/build signals
- Source metadata marks status as `works`.
- The module is itself a test/build signal: it exists to generate predictable command traffic and loopback state without hardware.
- Auto-config mode and configurable amplitude/period parameters make it easy to smoke-test attachment, AI/AO commands, DIO semantics, and module init/exit behavior.
