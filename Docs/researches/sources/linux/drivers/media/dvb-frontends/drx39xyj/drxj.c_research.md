# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d96d7411b55a_0001: lines 1-8991
- chunk_2c92cb820f6f_0002: lines 8992-12391

## Synthesized Findings

### chunk_d96d7411b55a_0001 lines 1-8991

# Chunk Research: chunk_d96d7411b55a_0001

Source: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c`  
Line range: 1-8991

## Scope

This chunk covers the beginning of the DRX39xxJ frontend implementation through the start of the QAM auto-lock logic. It defines driver constants, global default state, low-level I2C/register access helpers, HI and SCU command protocols, device capability discovery, MPEG/UIO/I2C bridge configuration, common AGC/frequency helpers, complete 8VSB setup and quality helpers, and most QAM setup including constellation-specific programming and the start of `qam64auto()`.

The chunk ends inside `qam64auto()`. Its normal return is visible at line 8990, but its `rw_error:` label and any subsequent QAM auto/channel control functions are outside this chunk.

## APIs And Entry Points In This Chunk

Low-level access:
- `drxbsp_i2c_write_read()` wraps Linux `i2c_transfer()` for read-only, write-only, and combined write-read transactions. It derives `struct drx39xxj_state` from `i2c_device_addr.user_data` and uses 7-bit I2C addresses by shifting the stored address right by one.
- `drxdap_fasi_read_block()`, `drxdap_fasi_write_block()`, `drxdap_fasi_read_reg16()`, `drxdap_fasi_read_reg32()`, `drxdap_fasi_write_reg16()`, and `drxdap_fasi_write_reg32()` implement the raw FASI register protocol, including short/long address encoding, chunking by `DRXDAP_MAX_*CHUNKSIZE`, little-endian conversion for 16/32-bit words, and optional single-master sequencing.
- `drxj_dap_read_reg16()` and `drxj_dap_write_reg16()` are the main 16-bit register APIs used by the rest of the chunk. They route audio-token-ring addresses through `drxj_dap_read_aud_reg16()` / `drxj_dap_write_aud_reg16()` and all other addresses through FASI.
- `drxj_dap_atomic_read_write_block()` and `drxj_dap_atomic_read_reg32()` use HI atomic-copy commands and a small scratch buffer in HI RAM for atomic accesses up to 8 words.
- `drxj_dap_scu_atomic_read_write_block()`, `drxj_dap_scu_atomic_read_reg16()`, and `drxj_dap_scu_atomic_write_reg16()` use SCU auxiliary atomic access for SCU-space updates, mainly to avoid races while the SCU is running.

Command protocols:
- `hi_command()` writes HI parameters and command registers, waits for command completion unless the command intentionally puts HI into sleep, and reads `SIO_HI_RA_RAM_RES__A`.
- `hi_cfg_command()` builds a HI config command from cached `struct drxj_data` fields and clears the one-shot sleep bit after successful command submission.
- `init_hi()` computes timing divider, bridge delay, wake-up key, slave/bridge control, and transmit timeout values, then applies them through `hi_cfg_command()`.
- `scu_command()` serializes SCU command submission: checks `SCU_RAM_COMMAND__A` is ready, writes up to five parameters, starts the command, polls for ready with `DRXJ_MAX_WAITTIME`, reads up to four result words, and maps SCU-reported errors to `-EINVAL` or `-EIO`.

Configuration/control helpers:
- `get_device_capabilities()` unlocks protected SIO registers, reads oscillator selection and JTAG/device ID fields, and populates capability flags such as `has_lna`, `has_ntsc`, `has_btsc`, `has_oob`, `has_smatx`, `has_smarx`, `has_gpio`, and `has_irqn`.
- `power_up_device()` wakes the demodulator through a dummy I2C write to the wake-up key address, then retries dummy reads until the device responds.
- `ctrl_set_cfg_mpeg_output()` configures FEC/MPEG output, pin drive modes, serial/parallel mode, inversion, static/dynamic clocking, Reed-Solomon byte handling, and RCN/DTO/FCT rates for 8VSB and QAM.
- `set_mpegtei_handling()`, `bit_reverse_mpeg_output()`, and `set_mpeg_start_width()` apply later MPEG output refinements for TEI handling, bit order, and start pulse width.
- `ctrl_set_uio_cfg()` configures UIO pin mode and caches UIO mode in `drxj_data`; `ctrl_uio_write()` drives UIO output values after checking the cached mode and capability flags.
- `ctrl_i2c_bridge()` sends HI bridge-control commands to open or close the tuner I2C bridge.
- `smart_ant_init()` configures smart-antenna transmit mode on SMA_TX and honors `smart_ant_inverted`.

Datapath helpers:
- `adc_sync_measurement()` and `adc_synchronization()` align analog/digital clock domains by measuring IQM AF phase registers and toggling the sample edge if needed.
- `init_agc()` initializes shared AGC SCU state for 8VSB and QAM, selects standard-specific RF/IF AGC configuration objects, writes AGC thresholds/timers/gains, and initializes IQM AF RF/IF DAC outputs.
- `set_frequency()` computes IQM frequency-shifter offset from IF, residual tuner offset, RF/tuner mirror flags, ADC folding, and standard-specific positive/negative image selection. It writes `IQM_FS_RATE_OFS_LO__A` and caches `iqm_fs_rate_ofs` and `pos_image`.
- `set_agc_rf()` and `set_agc_if()` apply RF/IF AGC modes (`AUTO`, `USER`, `OFF`) using either direct or SCU-atomic register helpers, update loop gains/polarity/speed/TOP/output level, and cache the requested AGC config.
- `set_iqm_af()` enables or disables the ADC, amplifier, phase detector, IF AGC DAC, and RF AGC DAC bits in `IQM_AF_STDBY__A`.

8VSB:
- `power_down_vsb()` stops the VSB demodulator through SCU, stops FEC/VSB/IQM blocks, conditionally powers down full IQM AF for primary shutdown, and disables MPEG output.
- `set_vsb_leak_n_gain()` applies VSB equalizer/leak/gain settings.
- `set_vsb()` performs full 8VSB startup: stops blocks, resets demodulator, configures IQM FS/RC/CF, writes filter taps, initializes VSB and FEC registers, measurement periods, AGC, AFE gain, pre-SAW, MPEG output, SCU VSB params, and starts SCU/IQM/VSB/FEC.
- `get_vsb_post_rs_pck_err()`, `get_vs_bpost_viterbi_ber()`, `get_vs_bpre_viterbi_ber()`, and `get_vsbmer()` read VSB quality counters and compute packet error count, BER-like counters, and MER using `log1_times100()`.

QAM:
- `power_down_qam()` stops FEC/QAM, sends SCU QAM stop, stops either all IQM or only subblocks depending on `primary`, and disables MPEG output.
- `set_qam_measurement()` programs RS and Viterbi measurement periods/prescales for QAM signal-quality reporting, with special constants for Annex B QAM64/QAM256.
- `set_qam16()`, `set_qam32()`, `set_qam64()`, `set_qam128()`, and `set_qam256()` write constellation-specific DQ quality tables, CMA radii, FSM thresholds, loop coefficients, and signal-power references.
- `set_qam()` is the main QAM setup routine. Its `op` mask supports full setup, constellation-only setup, and spectrum-only setup. It resets blocks, sends SCU environment/parameter commands, computes symbol-rate and IQM RC values, calls `set_qam_measurement()`, applies frequency shift, initializes IQM/CF/QAM/AGC/AFE/pre-SAW state, writes annex/constellation filter taps, calls the constellation-specific helper, configures MPEG output, starts QAM demodulation, and activates IQM/QAM/FEC comm blocks.
- `qam_flip_spec()` freezes QAM control loops, atomically reads IQM FS rate registers, flips spectral polarity, negates imaginary equalizer taps, waits for target FSM state, restores control enable bits, and updates cached `iqm_fs_rate_ofs` and `pos_image`.
- `qam64auto()` starts an Annex B QAM auto-acquisition state machine. It polls `ctrl_lock_status()`, uses `ctrl_get_qam_sig_quality()` and DVBv5 CNR stats to decide when demod lock is credible, flips sync pattern after a FEC-lock wait, optionally flips spectrum when mirror mode is automatic, and extends/reset timeouts around those transitions.

## Control Flow

The visible stack is layered:

1. Raw I2C access goes through `drxbsp_i2c_write_read()`.
2. Raw register reads/writes go through FASI helpers, with chunk splitting and short/long address encoding.
3. DRXJ-aware DAP wrappers intercept audio-token-ring addresses and expose normal 16-bit read/write behavior to higher layers.
4. HI and SCU command helpers provide serialized command protocols and atomic copy/access primitives.
5. Device setup helpers discover hardware capabilities, initialize HI, wake the chip, configure pins/UIO/MPEG/bridge behavior, and program common AGC/frequency state.
6. Standard-specific paths power down/start 8VSB and QAM, using shared AGC, frequency, MPEG, and SCU helpers.

The QAM path in `set_qam()` is gated by operation flags:
- `QAM_SET_OP_ALL` runs the full reset/configure/start sequence.
- `QAM_SET_OP_CONSTELLATION` recomputes constellation/env/measurement/symbol-rate/taps and restarts demodulation.
- `QAM_SET_OP_SPECTRUM` only recomputes the frequency-shifter image selection.

Error handling is mostly fail-fast: each register/SCU/HI call checks `rc != 0`, logs with `pr_err()`, and jumps to a common `rw_error:` returning the original error. There are notable exceptions listed under risks.

## State

Persistent driver state is primarily split across:
- `struct drxj_data` (`demod->my_ext_attr`): capability flags, active standard, constellation, frequency, bandwidth, mirror/image state, signal-quality measurement parameters, HI config cache, UIO modes, IQM FS/RC offsets, AGC/pre-SAW/PGA configs for QAM/VSB/ATV, MPEG quirks, OOB/audio fields, and safe-mode/pin restore values.
- `struct drx_common_attr` (`demod->my_common_attr`): firmware settings, clock/IF/tuner parameters, current channel/standard, MPEG output config, scan state, power mode, tuner polarity, capabilities, and bootloader flag.
- `struct i2c_device_addr`: I2C address/device ID plus `user_data`, which is assumed to point at `struct drx39xxj_state` for Linux I2C and frontend property access.
- Hardware state in SIO/HI/SCU/IQM/FEC/VSB/QAM registers. Many helpers cache only selected values, so the driver assumes it is the authoritative writer for large register groups during standard setup.

Important cached fields modified in this chunk include `osc_clock_freq`, `has_*` capabilities, `mfx`, `hi_cfg_*`, `uio_*_mode`, `iqm_fs_rate_ofs`, `iqm_rc_rate_ofs`, `pos_image`, `mirror`, `fec_rs_*`, `qam_vd_*`, `curr_symbol_rate`, `qam_*_agc_cfg`, `vsb_*_agc_cfg`, `qam_pre_saw_cfg`, `vsb_pre_saw_cfg`, and `common_attr->mpeg_cfg.enable_mpeg_output`.

## Dependencies

Local headers and register maps:
- `drx39xxj.h`, `drxj.h`, `drxj_map.h`, and `drx_driver_version.h` provide struct definitions, enums, register addresses, masks, bit shifts, constants, and helper macros used throughout this chunk.

Linux/kernel APIs:
- I2C: `struct i2c_msg`, `i2c_transfer()`, and `I2C_M_RD`.
- Timing: `jiffies`, `jiffies_to_msecs()`, `msecs_to_jiffies()`, `time_is_after_jiffies()`, `msleep()`, and `usleep_range()`.
- Memory/logging: `memcpy()`, `pr_err()`, `pr_warn()`, `pr_debug()`.
- DVB frontend state: `struct dtv_frontend_properties` is accessed in `qam64auto()` through `state->frontend.dtv_property_cache`.

Internal functions defined later or outside this chunk:
- `ctrl_lock_status()` is prototyped early and used by `qam64auto()`, but its implementation is beyond this chunk.
- `ctrl_power_mode()`, `power_down_aud()`, `ctrl_set_cfg_pre_saw()`, and `ctrl_set_cfg_afe_gain()` are prototyped early and called in this chunk or by startup paths, but their implementations are beyond this chunk.
- `ctrl_get_qam_sig_quality()` is forward-declared at line 8663 and used by `qam64auto()`, but its implementation is beyond this chunk.

Conditional compilation:
- `DRXJ_VSB_ONLY` excludes most QAM functionality.
- `DRXJ_SIGNAL_ACCUM_ERR` enables `get_acc_pkt_err()`.
- `DRXDAPFASI_LONG_ADDR_ALLOWED`, `DRXDAPFASI_SHORT_ADDR_ALLOWED`, and `DRXDAP_SINGLE_MASTER` alter register-access behavior.
- `DJH_DEBUG` adds an extra debug I2C transfer path in `drxbsp_i2c_write_read()`.

## Risks And Edge Cases

- `drxj_dap_atomic_read_reg32()` returns `0` when `drxj_dap_atomic_read_write_block()` returns a negative error. That converts an atomic read failure into success and leaves `*data` built from the zero-initialized local buffer.
- `drxbsp_i2c_write_read()` returns `0` when `state->i2c == NULL`, after logging an error. Callers treat `0` as success, so a missing adapter can be masked.
- Several protected-register sequences write `SIO_TOP_COMM_KEY__A` to unlock pad/SIO registers and may return before writing the lock value back. For example, unsupported UIO capability or mode cases in `ctrl_set_uio_cfg()` and `ctrl_uio_write()` can return directly after unlocking.
- In `init_agc()`, the IF AGC polarity block appears to modify `agc_rf` instead of `agc_if` when `common_attr->tuner_if_agc_pol` is true. This may be intentional hardware coupling, but it looks suspicious because `agc_if` is the value subsequently written to `IQM_AF_AGC_IF__A`.
- Many calculations assume non-zero denominators and constrained ranges. Some functions check selected zero cases (`set_qam()`, `set_qam_measurement()`), but `frac28()` and `frac_times1e6()` themselves do not guard against division by zero.
- `get_vsbmer()` computes `log1_times100((data_hi << 6) / 52)`. When `data_hi` is zero, `log1_times100(0)` returns zero, producing a high MER value rather than an error or saturation.
- `set_qam_measurement()` computes intermediate periods with 32-bit arithmetic and documents possible counter overflow without checking it.
- The code contains many magic register constants and comments indicating temporary patches or TODOs. This raises maintenance risk because behavior depends on undocumented firmware/register-map assumptions.
- `qam_flip_spec()` performs multiple loop-freeze/tap-negation writes and only restores control state on the success path. Errors in the middle can leave QAM loops frozen or taps partially modified.
- `qam64auto()` polls every 10 ms and bases decisions on `p->cnr.stat[0].svalue > 20800`, but the provenance and validity window of that DVBv5 stat are controlled by `ctrl_get_qam_sig_quality()` outside this chunk.

## Unresolved Cross-Chunk References

- The implementation of `ctrl_get_qam_sig_quality()` is outside this chunk, but `qam64auto()` depends on it to populate `p->cnr.stat[0].svalue`.
- The implementation of `ctrl_lock_status()` is outside this chunk, but `qam64auto()` relies on `DRXJ_DEMOD_LOCK`, `DRX_LOCKED`, and `DRX_NEVER_LOCK` transitions from it.
- `ctrl_set_cfg_pre_saw()` and `ctrl_set_cfg_afe_gain()` are called by `set_vsb()` and `set_qam()` but implemented later, so the actual pre-SAW/PGA register programming and validation are not visible here.
- `ctrl_power_mode()` and `power_down_aud()` are declared here but not implemented in this chunk. Their interactions with `power_up_device()`, HI sleep config, and standard power-down paths require later chunks.
- `qam64auto()` ends at the chunk boundary with its normal `return 0;`; its error label and following auto-detection/QAM control code are not visible here.
- Public Linux DVB frontend glue, attach/release, firmware upload, and module ops are beyond this chunk, so this report cannot determine how these helpers are exposed to userspace or serialized by frontend locks.


### chunk_2c92cb820f6f_0002 lines 8992-12391

# Chunk Research: chunk_2c92cb820f6f_0002

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c`
Line range: 8992-12391

## Scope

This chunk covers the final portion of the Micronas DRX39xxJ DVB frontend driver. It starts at the `rw_error` tail of `qam64auto()` from the previous chunk, then defines the QAM256 auto-lock helper, QAM channel selection, QAM/8VSB statistics paths, ATV and OOB shutdown/setup helpers, channel/standard/power controls, device open/close, firmware upload/verify, LNA GPIO handling, and the Linux DVB frontend callbacks/registration surface.

The chunk ends at module metadata for `drx39xxj_attach()` and `drx39xxj_ops`. It is not self-contained because many low-level register helpers, data structures, constants, and standard-specific setup helpers are defined earlier in the same source file or in included driver headers.

## APIs And Entry Points

- `qam256auto(demod, channel, tuner_freq_offset, lock_status)` polls QAM lock state, checks QAM MER/CNR, and optionally mirrors the spectrum for QAM256 auto-acquisition.
- `set_qam_channel(demod, channel, tuner_freq_offset)` validates requested QAM constellation/standard, programs QAM, and performs auto acquisition for Annex B or Annex C.
- `get_qamrs_err_count(dev_addr, rs_errors)` reads Reed-Solomon and SNC failure counters from QAM/FEC registers into `struct drxjrs_errors`.
- `get_sig_strength(demod, sig_strength)` maps IF/RF AGC register values to a relative 0-100 signal-strength value.
- `ctrl_get_qam_sig_quality(demod)` computes QAM MER/CNR, pre/post bit errors, bit counts, and block errors, then accumulates them in DVBv5 stats.
- `power_down_atv(demod, standard, primary)` stops ATV demod/audio and the relevant IQM blocks.
- `power_down_aud(demod)` stops the audio block and clears `ext_attr->aud_data.audio_is_active`.
- `set_orx_nsu_aox(demod, active)` changes OOB analog/NSU/AOX standby bits.
- `ctrl_set_oob(demod, oob_param)` either powers off OOB when `oob_param == NULL`, or programs an OOB downstream channel, filters, lock thresholds, pads, and starts OOB SCU operation.
- `ctrl_set_channel(demod, channel)` is the central channel-programming routine after the standard has been selected.
- `ctrl_sig_quality(demod, lock_status)` refreshes DVB statistics for VSB or QAM.
- `ctrl_lock_status(demod, lock_stat)` sends an SCU GET_LOCK command and maps firmware lock result words to `enum drx_lock_status`.
- `ctrl_set_standard(demod, standard)` powers down the previous demodulation mode, records the new standard, and performs minimal standard-specific preparation.
- `drxj_reset_mode(ext_attr)` initializes cached AGC, pre-SAW, and PGA configuration defaults based on LNA presence.
- `ctrl_power_mode(demod, mode)` drives device power-up/down sequencing and standard shutdown before low-power modes.
- `ctrl_set_cfg_pre_saw(demod, pre_saw)` and `ctrl_set_cfg_afe_gain(demod, afe_gain)` update cached and, when active, hardware pre-SAW/PGA settings.
- `drxj_open(demod)` initializes the chip, uploads/verifies firmware, resets driver state, writes version information, disables OOB/audio/LNA, and marks the demod open.
- `drxj_close(demod)` powers the device down and clears opened state.
- `drx_u_code_compute_crc()`, `drx_check_firmware()`, and `drx_ctrl_u_code()` implement firmware CRC, metadata scan, upload, and readback verification.
- `drxj_set_lna_state(demod, state)` uses UIO1 as a read/write GPIO to enable/disable the LNA.
- DVB frontend callbacks exposed through `drx39xxj_ops` include init, sleep, set frontend, read status, read BER, read strength, read SNR, read uncorrected blocks, I2C gate control, set LNA, tune settings, and release.
- `drx39xxj_attach(i2c)` is the exported symbol. It allocates driver state, clones default attribute templates, opens the device, initializes stats metadata, and returns `struct dvb_frontend *`.

## Control Flow

The QAM acquisition path begins when `ctrl_set_channel()` dispatches Annex A/B/C standards to `set_qam_channel()`. Explicit QAM64/QAM256 is only accepted for Annex B in this chunk; QAM16/32/128 are rejected there. The helper sets `ext_attr->constellation` and mirror state, calls `set_qam()`, then waits through `qam64auto()` or `qam256auto()`. The range only contains the full QAM256 loop; it repeatedly calls `ctrl_lock_status()`, uses `ctrl_get_qam_sig_quality()` to check CNR above 26.8 dB, extends its timeout after demod lock, and flips spectrum through `qam_flip_spec()` if FEC lock does not follow and channel mirror is auto.

For `DRX_CONSTELLATION_AUTO`, Annex B first tries QAM256, and if full lock is not reached it switches to QAM64. Before the QAM64 retry, it reads `SCU_RAM_QAM_CTL_ENA__A`, clears the acquisition-enable bit, forces the QAM FSM target to rate hunting, calls `set_qam(..., QAM_SET_OP_CONSTELLATION)`, restores the original control word, and then runs `qam64auto()`. Annex C auto mode only tries QAM64 with the same acquisition-disable/rate-hunting transition. On errors after auto mutation, `channel->constellation` is restored to `DRX_CONSTELLATION_AUTO`.

Statistics update is split by standard. `ctrl_sig_quality()` always tries to refresh relative strength through `get_sig_strength()`. For 8VSB, no-lock states mark all bit/block/CNR stats unavailable; lock states call VSB helpers for post-RS packet errors, pre/post Viterbi BER counters, and MER. For QAM standards, `ctrl_get_qam_sig_quality()` reads QAM RS counters, QAM slicer error power, SNC failure period, and Viterbi quadrature symbol errors. It derives MER via `log1_times100()`, derives Viterbi SER and RS counters from exponent/mantissa fields, updates DVBv5 stat scales, and accumulates counters into `dtv_property_cache`.

Standard and power control are layered. `ctrl_set_standard()` powers down the previous standard (`power_down_qam()` or `power_down_vsb()`), records the new standard, then performs a QAM firmware-version read or VSB leakage/gain setup. `ctrl_power_mode()` wakes the device first if necessary, resets cached AFE defaults on full power-up, or shuts down the active standard/audio/ATV path before writing `SIO_CC_PWD_MODE__A` and `SIO_CC_UPDATE__A`. Before deeper sleep modes, it reinitializes HI, sets the sleep bit in `ext_attr->hi_cfg_ctrl`, and sends `hi_cfg_command()`.

OOB setup has a long register-programming sequence. Passing `NULL` stops OOB via an SCU DEMOD_STOP command, powers down analog OOB blocks, stops `ORX_COMM_EXEC`, clears `ext_attr->oob_power_on`, and returns. Passing a real `struct drxoob` validates 70-130 MHz input in KHz, transforms frequency into an internal unit, interpolates the tracking filter config from `ext_attr->oob_trk_filter_cfg`, stops/resets OOB, sends SET_ENV with data-rate/spectrum/frequency/filter parameters, programs OOB pad drive, AGC thresholds, DDC, lock thresholds, PFI and Nyquist coefficients, starts ORX and SCU, enables OOB analog blocks, writes pre-SAW threshold, and marks OOB powered.

The Linux DVB callback flow is: `drx39xxj_attach()` allocates state and calls `drxj_open()` immediately. Later, `drx39xxj_set_frontend()` powers up, optionally opens the I2C gate for tuner programming, records tuner IF in KHz, maps `SYS_ATSC` to 8VSB or `SYS_DVBC_ANNEX_B` to Annex B QAM, calls `ctrl_set_standard()`, fills a default `struct drx_channel`, calls `ctrl_set_channel()`, then disables LNA. `drx39xxj_read_status()` calls `ctrl_lock_status()`, maps DRX lock states to Linux `FE_HAS_*` flags, and refreshes quality stats.

Firmware control is invoked from `drxj_open()`. The open routine powers up, discovers capabilities, soft-resets clock domains, disables analog/OOB/audio/MPEG outputs, stops SCU, temporarily marks the instance opened so firmware upload helpers can run, calls `drx_ctrl_u_code(..., UCODE_UPLOAD)`, optionally verifies with `UCODE_VERIFY`, then starts SCU, initializes scan parameters, default modes, smart antenna, driver version registers, OOB-off state, audio defaults, and LNA-off state. `drx_ctrl_u_code()` requests firmware from the kernel firmware API, checks magic/count, optionally scans aux version blocks, checks per-block CRC when enabled, writes each block through `drxdap_fasi_write_block()`, or verifies by chunked `drxdap_fasi_read_block()` plus `memcmp()`.

## State And Data Effects

- `demod->my_ext_attr` (`struct drxj_data`) is the main mutable state. This chunk reads and writes `standard`, `constellation`, `mirror`, `oob_power_on`, `aud_data.audio_is_active`, OOB filter/gain fields, AGC/PGA/pre-SAW caches, `reset_pkt_err_acc`, `hi_cfg_ctrl`, and `has_lna`.
- `demod->my_common_attr` stores power/open/firmware state. This chunk updates `current_power_mode`, `is_opened`, scan timeout/desired lock, microcode file/verification paths via attach defaults, and `intermediate_freq` after tuner IF discovery.
- `state->frontend.dtv_property_cache` accumulates DVBv5 statistics. Strength is stored as relative 0-65535. CNR uses `FE_SCALE_DECIBEL` and a signed value scaled by 1000 for QAM and by 100 for VSB helper output. Pre/post bit errors and counts plus block errors/counts are counter scales when available.
- The input `struct drx_channel` can be mutated. Auto QAM changes `channel->constellation` to QAM256 or QAM64 during acquisition and restores `AUTO` on successful return or on `rw_error` if `auto_flag` is set. Bandwidth can also be normalized or derived from symbol rate in `ctrl_set_channel()`.
- Hardware state is changed extensively through DAP/FASI register reads/writes and SCU commands. Effects include QAM FSM control, AGC/PGA/SAW configuration, IQM/ATV/AUD/ORX/SCU `COMM_EXEC` state, power-management level, pad drive settings, OOB filters, OOB lock thresholds, firmware memory contents, and LNA GPIO output.
- `drx39xxj_state` holds the I2C adapter, demod pointer, `frontend`, and `i2c_gate_open`. The gate state is changed only after `ctrl_i2c_bridge()` succeeds.
- `drx39xxj_attach()` allocates all owning objects and initializes stat lengths/scales. `drx39xxj_release()` closes hardware unless removed, then frees `my_ext_attr`, `my_common_attr`, `my_i2c_dev_addr`, `demod`, and `state`.

## Dependencies

- Low-level I/O helpers are outside this chunk: `drxj_dap_read_reg16()`, `drxj_dap_write_reg16()`, `drxdap_fasi_write_block()`, `drxdap_fasi_read_block()`, `scu_command()`, `hi_cfg_command()`, and `init_hi()`.
- Standard-specific helpers outside this range include `set_qam()`, `qam64auto()`, `qam_flip_spec()`, `set_vsb()`, `set_vsb_leak_n_gain()`, `power_down_qam()`, `power_down_vsb()`, `set_iqm_af()`, and VSB metric helpers.
- DVB/kernel APIs include `struct dvb_frontend`, `struct dtv_frontend_properties`, `request_firmware()`, `release_firmware()`, `kmemdup()`, `kfree()`, `memcpy()`, `memcmp()`, `jiffies`, `jiffies_to_msecs()`, `msleep()`, `do_div()`, and frontend/tuner ops.
- Firmware format dependencies include `DRX_UCODE_MAGIC_WORD`, `DRX_UCODE_CRC_FLAG`, `DRX_UCODE_MAX_BUF_SIZE`, `struct drxu_code_block_hdr`, big-endian word layout, and aux block version macros such as `DRX_ISMCVERTYPE()`.
- Register and bitfield constants for SCU/QAM/FEC/IQM/ATV/AUD/ORX/SIO are required for almost every operation and are defined in the same file's earlier generated registermap patches or included headers.
- Compile-time configuration changes behavior through `#ifndef DRXJ_VSB_ONLY`, `DRXJ_SIGNAL_ACCUM_ERR`, and `DJH_DEBUG`.
- The chunk relies on default global templates defined earlier: `drxj_default_demod_g`, `drxj_default_addr_g`, `drxj_default_comm_attr_g`, `drxj_data_g`, and `drxj_default_aud_data_g`.

## Risks And Failure Modes

- The chunk begins at the `rw_error` label for `qam64auto()` from the previous chunk. Any per-function analysis of QAM64 auto-lock needs the preceding lines for the full state machine.
- `ctrl_get_qam_sig_quality()` reuses variables `e` and `m` for Viterbi, RS, and post-RS calculations. Later bit-count updates use the final value of `e`, so understanding whether this is intentional requires checking original algorithm expectations and all call sites.
- QAM RS counters are explicitly read non-atomically. The code notes that values may contain unrelated measurement-period information if hardware updates between reads.
- QAM MER sets `qam_sl_mer = 0` when error power is zero. In many signal-quality formulas zero error power implies very high MER, so this may be a hardware-specific convention or a legacy bug.
- Several integer calculations can overflow or lose precision: bandwidth derives from `symbolrate * bw_rolloff_factor`, QAM error calculations use shifts based on firmware-provided exponents, post-RS BER multiplies by `742686`, and strength scaling uses integer division.
- `set_qam_channel()` mutates caller-provided `channel` during auto probing. It mostly restores `constellation`, but intermediate mirror and `ext_attr` state can remain changed according to acquisition attempts.
- `ctrl_sig_quality()` for QAM does not gate stats collection on lock status in this chunk, unlike VSB. It will call QAM stats helpers for QAM standards regardless of `lock_status`.
- `drx39xxj_read_status()` may use an uninitialized `lock_status` if `ctrl_lock_status()` fails before assigning a value. It logs and clears `*status`, but still enters the switch and calls `ctrl_sig_quality(demod, lock_status)`.
- `drx39xxj_set_powerstate()` returns `0` even when `ctrl_power_mode()` fails, hiding power-state errors from DVB core callers.
- `drx39xxj_i2c_gate_ctrl()` also returns `0` after `ctrl_i2c_bridge()` failure, though it logs and dumps the stack.
- `drx39xxj_set_frontend()` ignores errors from `drx39xxj_set_powerstate()`, tuner `set_params()`, tuner IF retrieval, I2C gate open/close, and final LNA disable. It maps different internal failures to `-EINVAL`, losing error detail.
- `drx_check_firmware()` bounds-checks aux block reads against the firmware size, but its version-block size check appears to require only `2 * sizeof(u16) + 2 * sizeof(u32)` while it reads one `u16` plus three `u32` values. The top-level `drx_ctrl_u_code()` loop itself does not perform the same full EOF checks before reading block headers and block payloads; it depends on earlier validation for upload and has less protection in verify mode.
- Firmware payload pointers are cast from `const u8 *` to `u8 *` and then to unaligned `__be16`/`__be32` pointers. This matches common kernel style in legacy drivers but can be alignment-sensitive on some architectures.
- `drxj_open()` temporarily sets `common_attr->is_opened = true` for firmware upload. If a failure occurs during that section, the shared `rw_error` clears it, but any helper that observes open state during the operation sees a transitional value.
- `drxj_close()` clears opened state even on power-down errors. This avoids repeated close attempts but can leave powered hardware after the software instance is considered closed.
- `drxj_set_lna_state()` always reconfigures UIO1 as read/write. This can conflict with other uses such as SAW switching if LNA support/state is not coordinated carefully.
- `ctrl_set_oob()` indexes `ext_attr->oob_trk_filter_cfg[index + 1]` after deriving `index` from frequency. Correctness depends on the table length and frequency range matching the formula exactly.

## Unresolved Cross-Chunk References

- Lines before 8992 contain the complete `qam64auto()` state machine and definitions of QAM state constants (`NO_LOCK`, `DEMOD_LOCKED`, `SYNC_FLIPPED`, `SPEC_MIRRORED`) used by `qam256auto()`.
- Earlier QAM setup helpers (`set_qam()`, `qam_flip_spec()`, QAM measurement-period setup, and QAM register constants) are required to understand why QAM64/QAM256 auto-lock transitions are sequenced this way.
- Earlier VSB helpers (`set_vsb()`, BER/MER getters, `power_down_vsb()`, `set_vsb_leak_n_gain()`) are needed to validate the VSB branch in `ctrl_set_channel()` and `ctrl_sig_quality()`.
- Earlier power and I/O helpers (`power_up_device()`, `set_iqm_af()`, `ctrl_set_cfg_mpeg_output()`, `ctrl_set_uio_cfg()`, `ctrl_uio_write()`, `ctrl_i2c_bridge()`) are required to understand the exact hardware transitions and possible error returns.
- Structure definitions for `struct drxj_data`, `struct drx_common_attr`, `struct drx_demod_instance`, `struct drx39xxj_state`, `struct drx_channel`, `struct drxoob`, and firmware record macros are outside this chunk.
- The exported frontend is only useful with external module consumers that call `drx39xxj_attach()`, and with a matching firmware file named by `DRX39XX_MAIN_FIRMWARE`.
- The chunk contains forward declarations for `drx_ctrl_u_code()` and `drxj_set_lna_state()` immediately before `drxj_open()`, but their prototypes and earlier declarations around line 1013 also need reconciliation in a full-file report.

