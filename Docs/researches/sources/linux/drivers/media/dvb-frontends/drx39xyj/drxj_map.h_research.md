# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_95b73ee57a5b_0001: lines 1-3809
- chunk_15bdc54eb043_0002: lines 3810-7750
- chunk_e1fe8e7a3349_0003: lines 7751-11618
- chunk_a7ef082c8ac1_0004: lines 11619-15055

## Synthesized Findings

### chunk_95b73ee57a5b_0001 lines 1-3809

# Chunk Research: chunk_95b73ee57a5b_0001

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

Line range: 1-3809

## Scope

This chunk is the opening 3,809 lines of a generated DRXJ hardware register map header. It contains copyright and generation metadata, the include guard, optional register-table declarations, and preprocessor constants for the first major DRXJ register banks. There are no C functions, structs, enums, loops, or runtime branches in this slice; its API surface is the collection of exported `#define` symbols consumed by driver code.

The visible macro families are:

- `ATV_*`: analog television communication, top-level control, carrier recovery, output, standby, and AFT registers.
- `AUD_*`: audio subsystem communication, audio top tracing, demodulator controls/status, DSP controls/status, and DSP memory windows.
- `FEC_*`: forward-error-correction top, deinterleaver, Reed-Solomon, output controller, and RAM base registers.
- `IQM_*`: IQ measurement/control blocks for frequency/clock rate, rotator, channel filter, analog front-end, and coefficient/rotator RAM.
- `ORX_*`: start of OOB receiver communication/top/front-end preprocessing registers, ending mid-register at `ORX_FWP_IQM_FRQ_W`.

## Exported API

The header exposes register metadata through a generated naming convention:

- `<REG>__A`: hardware address.
- `<REG>__W`: register or field width in bits.
- `<REG>__M`: bit mask.
- `<REG>__PRE`: preset/reset/default value.
- `<REG>_<FIELD>__B`, `__W`, `__M`, `__PRE`: bit offset, width, mask, and preset for subfields.
- `<REG>_<ENUM>` or `<REG>_<FIELD>_<ENUM>`: named legal or conventional values for fields.

When `_REGISTERTABLE_` is defined, the chunk includes `<registertable.h>` and declares external `drxj_map[]` and `drxj_map_info[]`. In the normal driver build, the public interface is macro-only.

Important visible register banks:

- `ATV_COMM_*` and `ATV_TOP_COMM_*` define common execution state (`STOP`, `ACTIVE`, `HOLD`), mailbox fields, interrupt request/status/mask/set-mask fields, and key constants such as `0xFABA`.
- `ATV_TOP_*` defines analog-video parameters: carrier recovery thresholds and loop coefficients, equalizer coefficients, rotation mode, modulation control, standard/polarity, video amplitude/peak, SIF gain, DAC/output formatting, standby, and override/SFR controls.
- `AUD_COMM_*`, `AUD_TOP_*`, `AUD_DEM_*`, and `AUD_DSP_*` define audio start/stop controls, observation muxes, trace FIFO registers, audio standard selection/result constants, demodulator status bits, RDS data/count fields, FM/NICAM/BTSC thresholds, I2S configuration, automatic volume control, audio matrixing, beeper, AV sync, firmware revision reads, and DSP memory base windows.
- `FEC_COMM_*`, `FEC_DI_*`, `FEC_RS_*`, and `FEC_OC_*` define common FEC execution and interrupt routing plus deinterleaver, Reed-Solomon metrics, output-controller synchronization, rate-control, FIFO, packet interface, OCR capture, and RAM base addresses.
- `IQM_COMM_*`, `IQM_FS_*`, `IQM_FD_*`, `IQM_RC_*`, `IQM_RT_*`, `IQM_CF_*`, and `IQM_AF_*` define IQM execution, rate/offset registers, QAM/VSB adjustment selectors, rotator settings, channel-filter taps and power measurement, analog front-end monitoring, ADC format, clipping/sense controls, AGC reads, PGA/reference settings, standby bits, and test/amux registers.
- `ORX_COMM_*`, `ORX_TOP_*`, and the start of `ORX_FWP_*` define OOB receiver execution, interrupt routing, top mode/rate selection, ADC interface formatting, FWP mailbox/mux fields, AAG length/threshold/counts, PFI coefficient presets, KR1 read/threshold, DGN mantissa/exp fields, and Nyquist coefficient addressing.

## Control Flow

This chunk has no executable control flow. It supports control flow in consumers by providing constants that driver routines pass into low-level register access helpers.

Visible control-state patterns:

- Most major blocks define `COMM_EXEC` values for `STOP`, `ACTIVE`, and sometimes `HOLD`. Consumers can transition hardware blocks by writing these values to the `__A` address.
- Many blocks expose `COMM_MB` control and observe bits plus mux selectors, giving consumers a consistent mailbox/observation model.
- Interrupt handling is represented as parallel `INT_REQ`, `INT_STA`, `INT_MSK`, and `INT_STM` registers. The naming suggests request, status, mask, and set-mask/state-mask paths rather than a C interrupt flow inside this file.
- FEC subblocks model event flow through status/mask bits for deinterleaver status/timeout, Reed-Solomon failure/measurement, and output-controller lock/lost/FIFO/OCR/status-change events.
- IQM and ORX blocks mirror the same top-level execution pattern, so runtime sequencing in `drxj.c` can stop lower blocks, program rate/filter/front-end registers, then reactivate the block.

## State Model

The state represented here is hardware state, not C object state.

- Reset or recommended defaults are encoded by `__PRE` macros. Examples include analog ATV defaults, FEC measurement periods and rate-control values, IQM filter/rotator defaults, and ORX mode/filter defaults.
- Bit masks and widths are the authority for valid writes and reads. Some registers use 1-bit control flags, while others expose packed mantissa/exponent formats, 10/12/15/16-bit counters, or split high/low rate words.
- Several status registers expose readback state: audio carrier/NICAM/stereo/RDS status, FEC lock/failure/measurement counters, IQM analog-front-end monitors and AGC values, and ORX AAG counters/KR1 amplitude.
- Some macros define semantic value sets that correspond to higher-level driver concepts, such as audio standards, AV sync mode, I2S polarity/word length, FEC annex, QAM/VSB adjustment selection, transport interface inversion, and OOB data rates.
- The file itself does not enforce field composition. Consumers must combine values and masks correctly before writing registers.

## Dependencies

Direct dependencies visible in this chunk:

- The include guard is `__DRXJ_MAP__H__`.
- Optional `_REGISTERTABLE_` builds depend on `<registertable.h>` and external definitions of `register_table_t`, `register_table_info_t`, `drxj_map`, and `drxj_map_info`.

Observed repository consumers:

- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c` includes this header and uses these macros with DAP/FASI access helpers such as register reads/writes and block writes.
- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.h` stores shadows for some ATV top registers, including equalizer coefficients and analog-video thresholds.
- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drx_driver.h` defines higher-level audio/FEC configuration enums whose values are mapped to the hardware constants from this header by implementation code.

## Risks

- This is generated code marked "DO NOT CHANGE"; manual edits risk diverging from the hardware register source and from any register-table generation flow.
- Macro values are untyped and globally visible. Incorrect value composition, missing masks, or writing an enum value intended for one field into another field can compile cleanly while programming hardware incorrectly.
- Width and mask metadata are easy to misuse with multiword registers. Several rates/counters are split into low/high registers, and consumers must use the correct 16-bit or 32-bit access helper.
- Some fields use inverted or revision-specific semantics. Examples in this chunk include A1/A2 standby values with opposite active/standby encodings and audio status bits where a set bit can mean "not detected" or "bad".
- Duplicate addresses appear for different semantic views, such as NICAM additional bits/CIB at the same address. This can be intentional aliasing but is risky for generic register-table tooling or naive deduplication.
- The chunk includes memory/RAM base addresses without size metadata (`FEC_*_RAM__A`, `AUD_*_DRAM/PRAM`, `IQM_RT_RAM__A`). Block writes need bounds from other sources.
- Because this file contains hardware ABI constants, any truncation or regeneration mismatch would affect runtime tuning, lock detection, BER reporting, and analog/OOB setup.

## Unresolved Cross-Chunk References

- The chunk ends at line 3809 after `ORX_FWP_IQM_FRQ_W__M`; `ORX_FWP_IQM_FRQ_W__PRE` is on the next line outside this chunk. The complete register metadata for `ORX_FWP_IQM_FRQ_W` must be completed by the following chunk.
- ORX processing continues after this slice with `ORX_EQU_*` and likely later OOB receiver blocks. This report only covers `ORX_COMM`, `ORX_TOP`, and the beginning of `ORX_FWP`.
- Later source chunks likely define QAM, VSB, SCU RAM, and additional ORX register banks referenced by `drxj.c`; whole-file analysis must merge those banks with the ATV/AUD/FEC/IQM/partial-ORX coverage here.
- Register-table definitions for `_REGISTERTABLE_` are only declared here. Their storage and any generated metadata arrays are outside this chunk or outside this header.


### chunk_15bdc54eb043_0002 lines 3810-7750

# Chunk Research: chunk_15bdc54eb043_0002

Source: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`
Line range: 3810-7750

## Scope

This chunk is part of the generated DRXJ register map header. It contains preprocessor constants only: register addresses (`__A`), field widths (`__W`), field masks (`__M`), power-on/default values (`__PRE`), bit offsets (`__B`), and enumerated values for hardware and firmware-visible state. There are no C functions, structs, or executable branches in this line range.

The first line, `ORX_FWP_IQM_FRQ_W__PRE`, is the tail of an `ORX_FWP` register definition that begins before this chunk. The last line, `SCU_RAM_ORX_MER_MIN_DB__A`, starts a `SCU_RAM_ORX` register definition that continues after this chunk.

## API Surface

The API exported by this chunk is a large set of C macros used by the DRXJ driver to address hardware registers through the DAP/FASI access helpers included by `drxj.c`.

Major macro families in this range:

- `ORX_EQU_*` at `0x2030000+`: OOB equalizer control, mailbox, interrupt state/mask/sticky-mask, feed-forward and feedback filter coefficients, equalizer error/MER registers, and sync length.
- `ORX_DDC_*` at `0x2040000+`: OOB digital down-converter control, mailbox, interrupt registers, quadrant decode mapping, differential/coherent decode selection, and output frequency offset settings.
- `ORX_CON_*` at `0x2050000+`: OOB carrier/timing/control-loop registers, reset bits, carrier phase/frequency/amplitude readbacks, loop gains, amplitude/phase thresholds, wave-lock controls, and timing-loop settings.
- `ORX_NSU_*` at `0x2060000+`: OOB analog/front-end namespace for standby controls, LO frequency/mode/power, saw/pre-saw threshold, tuner RF/IF/BPF gain words, and noise-shaper bit swaps.
- `ORX_TST_*` at `0x23f0000+`: OOB test block execution and AOX test register.
- `QAM_COMM_*`, `QAM_TOP_*`, `QAM_FQ_*`, `QAM_SL_*`, `QAM_DQ_*`, `QAM_LC_*`, `QAM_VD_*`, `QAM_SY_*`: QAM demodulator common control, annex/constellation selection, feed-forward equalizer, slicer, decision-feedback equalizer, loop controller, Viterbi decoder, and sync block registers.
- `QAM_VD_ISS_RAM__A`, `QAM_VD_QSS_RAM__A`, `QAM_VD_SYM_RAM__A`: base addresses for QAM Viterbi-related RAM windows.
- `SCU_COMM_*`, `SCU_TOP_*`, `SCU_LOW_RAM__A`, `SCU_HIGH_RAM__A`: system-control-unit execution/state registers and RAM base markers.
- `SCU_RAM_AGC_*`, `SCU_RAM_FEC_*`, `SCU_RAM_GPIO__A`, `SCU_RAM_INHIBIT_*`, `SCU_RAM_HTOL_*`, `SCU_RAM_TR_*`, `SCU_RAM_ATV_*`, `SCU_RAM_ORX_*`: SCU high-RAM firmware variables for AGC, FEC counters, GPIO/debug transport buffers, ATV measurement/control values, and beginning of OOB runtime state.

The header-wide optional `_REGISTERTABLE_` section is outside this chunk, but these macros participate in the same generated map contract. Consumers generally use the `__A` symbols with `drxj_dap_read_reg16`, `drxj_dap_write_reg16`, `drxdap_fasi_write_reg32`, or `drxdap_fasi_write_block`.

## Register Families And State

### ORX Equalizer

`ORX_EQU_COMM_EXEC` exposes the standard generated execution state values `STOP`, `ACTIVE`, and `HOLD`. The mailbox register has control/observe bits plus 3-bit control and observe mux selectors. Interrupt status, mask, and sticky-mask bits distinguish feed-forward-filter read and feedback-filter read events.

The equalizer coefficient area defines:

- Feed-forward filter controls: scale, LMS update enable, step size, leakage, rewrite control, and complex coefficients `C0` through `C10`.
- Feedback filter controls: LMS update enable, step size, leakage, rewrite control, and complex coefficients `C0` through `C5`.
- Coefficients are 12-bit real/imaginary fields. `ORX_EQU_FFF_C4RE_RW__PRE` defaults to `0x400`, making it the centered/default tap while most neighboring taps default to zero.
- Error source selection switches between CMA and DDA error, and test input selection switches between CMA and DDA signal inputs.
- Read-only error/MER-like state includes `EDI`, `EDQ`, `ECI`, `ECQ`, and `MER`.

### ORX DDC, Carrier, NSU, Test

`ORX_DDC_DEC_MAP_W` maps four quadrants and has a differential-decoding bit. `ORX_DDC_OFO_SET_W` packs phase, CRX high-time, inversion, and disable bits into one 16-bit word. The driver later resets this register to `ORX_DDC_OFO_SET_W__PRE` during OOB setup.

`ORX_CON_RST_W` exposes individual reset bits for carrier phase (`CPH`), timing (`CTI`), negative/positive kernel paths (`KRN`/`KRP`). The surrounding carrier loop registers carry phase, frequency, amplitude readbacks and tuning constants. These are low-level loop-control surfaces; incorrect masks or defaults would affect OOB acquisition and tracking.

`ORX_NSU_AOX_STDBY_W` is an 8-bit power/standby bitmap for ADC, AMP, BIAS, PLL, PD, TAGC IF/RF, and filter. The generated enum names encode two silicon profiles (`A1` and `A2`) where "on" and "off" sometimes map in opposite semantic directions. The driver uses the `A2_ON` constants as a grouped power-control mask.

### QAM Common, Top, Equalizers, Slicer

`QAM_COMM_INT_REQ` exposes request bits for QAM slicer (`SL`), loop controller (`LC`), Viterbi decoder (`VD`), and sync (`SY`) subblocks. `QAM_TOP_ANNEX` enumerates annex A/B/C/D and `QAM_TOP_CONSTELLATION` enumerates none, QPSK, and QAM8 through QAM256.

`QAM_FQ_*` defines the feed-forward equalizer. Its mode register contains tap reset, tap LMS update, and tap drain bits. It also exposes MU/LA factors, center-tap index/value, and a 24-complex-tap table (`EL0` through `EL23`, real/imaginary, 12-bit). The generated defaults place the center tap at index `0x13` with value `0x600`.

`QAM_SL_*` defines slicer control and status: mailbox muxing, interrupts for median error and MER, slicer mode selection for LC/DQ/VD, rotation disables, DFE disable, radius mix, tilt compensation, K factor, median filter parameters, alpha, phase limit, MTA length, median error, and error power.

`QAM_DQ_*` defines the decision-feedback equalizer. Its mode bits mirror reset/LMS/drain control and add a feedback mode selector with CMA, radius, DFB, and trellis modes. It has CMA ratio presets for QPSK/QAM16/QAM64/QAM256/QAM1024, quality weighting controls/functions, raw-error state, and a 28-complex-tap table (`EL0` through `EL27`, real/imaginary, 12-bit).

### QAM Loop Controller, Viterbi, Sync

`QAM_LC_*` defines loop controller mailbox and interrupts (`READY`, `OVERFLOW`, `FREQ_WRAP`), enable bits, loop coefficients (`CA`, `CF`, `CF1`, `CP`, `CI`, `EP`, `EI`), quality lookup table entries, equalizer timing offset, LPF factors, rate/frequency/symbol-frequency controls, MTA length, amplitude/radius/phase registers, and related limits. The driver writes many of these during QAM tuning and recovery.

`QAM_VD_*` defines Viterbi decoder state: status, unlock, min/max thresholds, traceback value, measurement period/prescale, delta path metric, quadrature-symbol and symbol error counters with fixed mantissa/exponent fields, and relock count.

`QAM_SY_*` defines QAM sync state: lock/unlock/timeout/control-word interrupt bits, sync status, timeout, low/acquire/high watermarks, unlock flag, and control word. The driver adjusts `QAM_SY_TIMEOUT` and sync watermarks during QAM setup and resume paths.

### SCU And Firmware RAM

`SCU_COMM_EXEC` and `SCU_TOP_COMM_EXEC` follow the same `STOP`/`ACTIVE`/`HOLD` convention as other blocks. `SCU_TOP_MWAIT_CTR` controls memory-wait selection and NMI/ready behavior. `SCU_LOW_RAM__A` and `SCU_HIGH_RAM__A` are base markers for firmware-visible RAM windows.

The `SCU_RAM_AGC_*` area from `0x831e96` through `0x831ec3` holds AGC state and tuning variables:

- RF max, fast control delays, KI counters/cycle lengths, RF sense deviation min/max.
- `SCU_RAM_AGC_KI` packs digital gain, RF gain, IF gain, IF AGC disable, IF polarity inversion, and RF polarity inversion.
- `SCU_RAM_AGC_KI_RED` packs inner/RF/IF reduction values.
- Min/max gain thresholds, clip/sense sums, clip/sense cycle counters, direction timeouts/windows/steps.
- Input gain current/target/min/max and IF/RF accumulator high/low words.

`SCU_RAM_FEC_*` exposes firmware counters for measurement count, accumulated corrected codewords, accumulated uncorrected codewords, accumulated error bits, packet failures, and GPIO. The corrected codeword low/high pair is used as a 32-bit value by driver code.

`SCU_RAM_TR_SHORT_BUF_*` and `SCU_RAM_TR_LONG_BUF_*` are contiguous 16-bit debug/transport buffers. `SCU_RAM_ATV_*` defines analog TV measurement values and AGC/backporch parameters. The visible `SCU_RAM_ORX_*` entries define OOB firmware runtime state for RF RX frequency value, data-rate enumeration, SCU lock state, lock bitmap, target mode, and the start of MER minimum dB.

## Control Flow

This chunk has no executable control flow. It encodes hardware and firmware state machines as constants:

- All `*_COMM_EXEC` registers use the generated three-state convention: `STOP`, `ACTIVE`, and `HOLD`.
- Mailbox registers expose control/observe bits and mux selections used to steer observation/control paths.
- Interrupt groups follow a common pattern of request/status/mask/sticky-mask registers.
- QAM equalizer mode bits (`TAPRESET`, `TAPLMS`, `TAPDRAIN`) and ORX equalizer update bits trigger hardware-side transitions.
- SCU RAM values are firmware-owned state variables. Driver control flow writes them before issuing SCU commands or starting demodulator modes.

Observed driver usage in `drxj.c`:

- `drxj.c` includes this header and uses the macros as register addresses and bit masks.
- AGC setup writes many `SCU_RAM_AGC_*` variables and modifies `SCU_RAM_AGC_KI`/`SCU_RAM_AGC_KI_RED` fields with masks and shifts.
- FEC counters from this chunk are reset and read through both 16-bit and 32-bit register helpers.
- QAM setup uses `QAM_TOP_ANNEX_*`, QAM equalizer/loop/sync registers, `QAM_DQ_QUAL_FUN0__A` block writes, and `QAM_VD_*` measurement/error registers.
- OOB setup uses `ORX_NSU_AOX_STDBY_W`, `ORX_DDC_OFO_SET_W`, `ORX_NSU_AOX_LOPOW_W`, `SCU_RAM_ORX_RF_RX_DATA_RATE_*`, and `SCU_RAM_ORX_TARGET_MODE_*`.
- SCU firmware startup/stop paths write `SCU_COMM_EXEC__A` with `SCU_COMM_EXEC_ACTIVE` or `SCU_COMM_EXEC_STOP`.

## Dependencies

Compile-time dependencies:

- The file is a generated header guarded by `__DRXJ_MAP__H__`.
- Under `_REGISTERTABLE_`, the complete header depends on `registertable.h` and declares `drxj_map` tables. That conditional section is outside this chunk but applies to this generated map as a whole.

Runtime dependencies:

- These definitions are meaningful only with the DRXJ DAP/FASI bus access layer used by `drxj.c`.
- Address constants and bit layouts must match the firmware/register map generated from `reg_map` in 2010.
- Several SCU RAM symbols in this chunk are consumed together with command/parameter/result macros located later in `drxj_map.h`.
- OOB `SCU_RAM_ORX_*` state in this chunk depends on additional `SCU_RAM_ORX_*` thresholds and gain-correction constants defined after line 7750.

## Risks

- Generated-file drift: hand-editing any address, mask, width, or default can silently break hardware access. The header explicitly states it was generated and should not be changed.
- Packed bitfield risk: many driver writes use read/modify/write with masks and shifts. A wrong `__B` or `__M` value would corrupt neighboring hardware state, especially in `SCU_RAM_AGC_KI`, `SCU_RAM_AGC_KI_RED`, `ORX_DDC_OFO_SET_W`, and QAM mode registers.
- Width/sign risk: several registers are 8-, 9-, 11-, 12-, 14-, or 15-bit values carried in 16-bit access helpers. Driver code also writes negative values cast to `u16` for some OOB thresholds outside this exact slice; consumers must know which fields are signed firmware quantities despite unsigned masks.
- Contiguous-table risk: QAM tap arrays and SCU debug buffers are represented as individually named addresses but are used like contiguous memory regions in driver loops and block writes. Any skipped address or wrong stride would affect all following tap/buffer access.
- Split 32-bit counter risk: `SCU_RAM_FEC_ACCUM_CW_CORRECTED_LO__A` and the following high word are used as a 32-bit counter. Endianness, alignment, and low-address selection matter when using `drxdap_fasi_write_reg32`.
- Silicon-profile naming risk: `ORX_NSU_AOX_STDBY_W_*_A1_*` and `*_A2_*` constants can map opposite semantics onto the same bit value. Driver code must choose the correct profile constants.
- Boundary risk: this chunk starts and ends mid-register-family, so a per-file summary must merge it with adjacent chunks before treating the `ORX_FWP` and `SCU_RAM_ORX` groups as complete.

## Unresolved Cross-Chunk References

- `ORX_FWP_IQM_FRQ_W__PRE` at line 3810 belongs to an `ORX_FWP` definition whose address/width/mask and related fields are defined before this chunk.
- The final visible macro, `SCU_RAM_ORX_MER_MIN_DB__A`, lacks its width/mask/default in this chunk; those are expected immediately after line 7750.
- Additional `SCU_RAM_ORX_*` constants used by OOB setup in `drxj.c`, such as frequency gain correction and lock thresholds, are outside this range.
- SCU command and parameter/result mailboxes (`SCU_RAM_COMMAND__A`, `SCU_RAM_PARAM_*__A`, command enum values) are outside this range but interact with the SCU execution and RAM variables defined here.
- `SCU_RAM_QAM_*` firmware RAM variables used heavily by QAM setup in `drxj.c` are outside this range, while hardware-side QAM LC/DQ/FQ/SY/VD registers are inside it.
- Earlier header constants such as `DRXJ_QAM_SL_SIG_POWER_*` are outside this chunk but are used with QAM slicer/error-power calculations that read registers defined here.


### chunk_e1fe8e7a3349_0003 lines 7751-11618

# Chunk Research: chunk_e1fe8e7a3349_0003

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`
Line range: 7751-11618

## Scope

This chunk is a data-only slice of the DRX39xyJ/DRX-J frontend hardware map. It contains C preprocessor constants for register addresses, bit offsets, widths, masks, reset/preload values, and symbolic field values. There are no functions, structs, typedefs, executable statements, or include directives in this range.

The visible map continues a `SCU_RAM_ORX_*` block from the previous chunk, covers ATV/QAM/VSB demodulator RAM registers and the generic SCU command/version area, then switches to several SIO register spaces: common SIO control, top-level ID/key registers, host-interface random-access RAM, host-interface trap/debug/control registers, clock-control registers, serial-access TX/RX registers, and the beginning of PDR pin/drive configuration.

This range contains 3,247 `#define` lines: 387 address macros ending in `__A`, 344 bit-position macros ending in `__B`, 732 width macros ending in `__W`, 731 mask macros ending in `__M`, 731 preload macros ending in `__PRE`, and 322 symbolic enum/value definitions.

## APIs And Data Defined

- The public API is a generated macro namespace used by the DRX-J driver. Top-level register macros follow the pattern `<REGISTER>__A`, `<REGISTER>__W`, `<REGISTER>__M`, and `<REGISTER>__PRE`; field macros add `<FIELD>__B`, `<FIELD>__W`, `<FIELD>__M`, and `<FIELD>__PRE`.
- `SCU_RAM_ORX_*` at addresses `0x831F07` through `0x831F47` defines out-of-band receiver gain, lock, frequency, phase, timing, equalizer, filter, and reset controls. It includes RF/IF gain limits, AGN/DGN/FRQ/PHA/TIM/EQU lock thresholds/windows/masks, frequency gain correction constants for 1544/2048/3088 kbps modes, and reset nibbles for CPH/CTI/KRN/KRP blocks.
- `SCU_RAM_ATV_*` at `0x831F48` through `0x831F73` defines analog-TV standard selection, detection and lock state, AGC mode bits, reserved slots, video/SIF gains, IIR/rate/local-oscillator tuning values, modulation control, KI limits, and default threshold values for specific standards or modulation polarity.
- `SCU_RAM_QAM_*` at `0x831F74` through `0x831FD6` defines QAM environment parameters, active status, FSM thresholds, loop-controller coefficients, equalizer CMA radii, control-enable bits, events, scheduled events, tasklets, AGC offsets, FSM/error/equalizer state, and reserved read/write words. Important symbolic fields include Annex A/B/C/D, QAM 16/32/64/128/256 constellations, interleave profiles, FSM target/active states, lock levels, and event bits.
- `SCU_RAM_VSB_*` at `0x831FD7` through `0x831FEA` defines VSB mode/control, notch threshold, reserved words, AGC power target, outer-loop cycle, field number, and segment number.
- `SCU_RAM_DRIVER_VER_*`, `SCU_RAM_PARAM_15` through `SCU_RAM_PARAM_0`, `SCU_RAM_COMMAND`, and `SCU_RAM_VERSION_*` at `0x831FEB` through `0x831FFF` define the SCU mailbox/command ABI. `SCU_RAM_COMMAND` combines a low-byte command with a high-byte standard selector, while `SCU_RAM_PARAM_0/1` expose common command results and standard/lock result values.
- `SIO_COMM_*` and `SIO_TOP_*` at `0x400000` and `0x410000` spaces define SIO execution state, interrupt request/status/mask/sticky registers, the top-level unlock/update key `0xFABA`, and JTAG ID words.
- `SIO_HI_RA_RAM_*` at `0x420010` through `0x42007F` defines two slave access slots, semaphore/result/command words, parameter words reused by multiple host-interface commands, I2C control, and eight virtual-block mapping entries with offsets.
- `SIO_HI_IF_*` at `0x430000` and `0x440000` spaces defines trap breakpoint/stack RAM, host-interface command execution states including `STEP`, stack pointer registers, breakpoint index, and breakpoint address.
- `SIO_CC_*` at `0x450000` and `0x450010` onward defines clock-control execution, PLL reference/lock/bypass controls, PLL test/lock status, clock delay/invert mode, power-down level/use-lock bits, soft reset bits, and update key.
- `SIO_SA_*` at `0x460000` onward defines serial-access execution, interrupt bits for TX end/TX buffer empty/RX end/RX buffer full, prescaler, TX data/length/command/status, and RX data/length/command/status.
- `SIO_PDR_*` at `0x7F0000` and `0x7F0010` through `0x7F002D` defines PDR execution plus monitor/fallback/SMA/UIO/PWM/OHW/I2S/GPIO/IRQ/OOB/MPEG-data pin configuration. Repeated pin config fields use `MODE`, `DRIVE`, `KEEP`, and `UIO` bit groups. The chunk ends inside `SIO_PDR_MD3_CFG`, after the `DRIVE__W` field.

## Control Flow

There is no local runtime control flow. The control-flow impact is indirect: C code includes this header and passes these numeric constants to DRX-J register access helpers.

Representative consuming flow visible in `drxj.c` is:

1. The driver includes `drxj_map.h`.
2. Higher-level operations prepare SCU command/parameter structures or raw register values.
3. Helpers such as `drxj_dap_read_reg16()` and `drxj_dap_write_reg16()` use `*__A` address macros to access device registers.
4. SCU command paths poll `SCU_RAM_COMMAND__A`, write composed command values such as `SCU_RAM_COMMAND_STANDARD_QAM | SCU_RAM_COMMAND_CMD_DEMOD_START`, and then interpret parameter/result registers.
5. Pin setup paths write PDR config addresses such as `SIO_PDR_MD3_CFG__A`.

The macro values therefore encode firmware and hardware protocol branches used elsewhere: demodulator reset/start/stop/get-lock commands, standard selection for ATV/QAM/VSB/OFDM/OOB/TOP, lock-state interpretation, serial-access TX/RX state, clock-control state, and PDR pin mode programming.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- Consumers use these constants to read and write hardware/firmware state. A wrong address or mask would redirect access to the wrong SCU RAM or SIO register.
- SCU demodulator state represented here includes ORX gain/lock tracking, ATV detection and AGC state, QAM constellation/interleave/rate/lock/event/FSM/equalizer state, VSB field/segment tracking, generic parameter registers, command register, and firmware version nibbles.
- SIO state represented here includes execution state machines, interrupt state/mask/sticky registers, virtual block mapping, host-interface access slots, clock/PLL/power/reset state, serial access buffers, and physical pin drive/keep/mode settings.
- Preload constants are part of the hardware configuration contract. Many default values are zero, but several are significant, including ATV/QAM standard constants, QAM threshold/radius defaults, SIO top/update key `0xFABA`, SIO HI RA defaults such as device ID `0x52` and block/bank `0x82`, parameter preload `0x95FF`, and PDR config defaults such as `0x10` or `0x50`.
- Some symbolic command IDs intentionally overlap by command group. For example QAM IRQ command values `0x80` through `0x85` share values with DEBUG command IDs `0x80` through `0x84`; the high-byte standard or caller context determines interpretation.

## Dependencies

- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c` includes this header and directly uses representative macros from this chunk, including `SCU_RAM_COMMAND__A`, `SCU_RAM_COMMAND_STANDARD_*`, `SCU_RAM_COMMAND_CMD_*`, and `SIO_PDR_MD3_CFG__A`.
- Register I/O depends on driver helpers such as `drxj_dap_read_reg16()` and `drxj_dap_write_reg16()` in `drxj.c`; this header only supplies addresses, masks, and values.
- SCU command semantics depend on firmware running behind `SCU_RAM_COMMAND__A` and the parameter/result registers. The header exposes command IDs and result encodings but not the firmware implementation.
- The QAM, ATV, VSB, OOB, and SIO symbolic values are coupled to Linux DVB frontend mode-selection and tuning logic in the surrounding driver, but the policy and sequencing live outside this chunk.
- Related register maps, such as `sources/linux/drivers/media/dvb-frontends/drxk_map.h`, have similar SCU command/lock constants for another DRX family; they are useful for comparison but are not interchangeable contracts.

## Risks And Invariants

- Numeric fidelity is the main invariant. This generated map is a hardware ABI; changing a single address, width, mask, or symbolic value can break tuning, lock detection, interrupt handling, firmware commands, or pin configuration.
- Address macros and field masks must stay aligned. A `__B`/`__W`/`__M` mismatch can silently corrupt adjacent bits in multi-function registers such as `SCU_RAM_QAM_LOCKED`, `SCU_RAM_COMMAND`, `SIO_HI_RA_RAM_PAR_*`, `SIO_CC_PLL_MODE`, and the repeated `SIO_PDR_*_CFG` registers.
- Overlapping symbolic values are not automatically duplicates. Command values are reused across command groups, and lock/result encodings are reused across QAM/SCU parameter contexts.
- Reserved registers and `RSV_*` words should not be removed or repurposed casually; they preserve address spacing and may be required by firmware or future silicon variants.
- The PDR pin configuration block is repetitive and easy to copy incorrectly. Defaults differ by pin group: many GPIO/OOB configs preload `0x10`, while MPEG data pins preload `0x50` with `KEEP` default `0x40`.
- The requested line range starts after the address macro for `SCU_RAM_ORX_MER_MIN_DB__A`, leaving only its width/mask/preload visible. Chunk-local validation must treat that register as continued from the previous chunk.
- The requested line range ends in the middle of `SIO_PDR_MD3_CFG`; its `DRIVE__M`, `DRIVE__PRE`, `KEEP`, and `UIO` fields are outside this chunk. Chunk-local validation must not report the visible `DRIVE__W` as an incomplete definition without considering the next chunk.

## Unresolved Cross-Chunk References

- Lines before 7751 contain the file header, include guard, earlier register blocks, and the missing `SCU_RAM_ORX_MER_MIN_DB__A` address macro for the first visible register in this chunk.
- Lines after 11618 finish `SIO_PDR_MD3_CFG`, continue later PDR pin configuration registers, and eventually close the generated header.
- The exact SCU firmware behavior for each `SCU_RAM_COMMAND_CMD_*` value is not present in this header and must be inferred from `drxj.c` command sequencing and device firmware behavior.
- Bitfield helper macros, if any, that combine `__B`, `__W`, and `__M` definitions are outside this chunk.
- The full initialization order for ORX/ATV/QAM/VSB/SIO registers is outside this chunk in the surrounding driver code.


### chunk_a7ef082c8ac1_0004 lines 11619-15055

# Chunk Research: chunk_a7ef082c8ac1_0004

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`  
Line range: 11619-15055

## Scope

This chunk is the final section of `drxj_map.h`, a generated-style register map header for the DRX39xyJ DVB frontend. It contains only C preprocessor `#define` constants and the closing `#endif`; there are no functions, structs, enums, executable statements, local comments, or includes in this line range.

The range starts inside the `SIO_PDR_MD3_CFG` pad-configuration block and continues through the remaining SIO pad/GPIO function definitions. It then covers the VSB demodulator register namespace from top-level communication and interrupt registers through VSB acquisition/tracking/equalizer/system-state controls, AGC/notch/phase-lock measurement registers, `SYSCTRL_RAM0`/`SYSCTRL_RAM1` coefficient and ratio windows, and final `VSB_TCMEQ_RAM`, `VSB_FCPRE_RAM`, and `VSB_EQTAP_RAM` memory aliases. Line 15055 is the file-level `#endif`.

## APIs And Data Surface

The exported API is macro-only. Consumers include this header to obtain register addresses (`__A`), register widths (`__W`), masks (`__M`), preset/reset-like values (`__PRE`), bit offsets (`__B`), and named field constants. The visible macro naming convention is consistent with earlier parts of the file:

- Whole-register metadata uses names such as `VSB_TOP_LOCKSTATUS__A`, `VSB_TOP_LOCKSTATUS__W`, `VSB_TOP_LOCKSTATUS__M`, and `VSB_TOP_LOCKSTATUS__PRE`.
- Field metadata uses names such as `VSB_TOP_LOCKSTATUS_LOCK__B`, `__W`, `__M`, and `__PRE`.
- Enumerated or symbolic field values appear for several controls, for example `VSB_COMM_EXEC_STOP`, `VSB_COMM_EXEC_ACTIVE`, `VSB_COMM_EXEC_HOLD`, `VSB_TOP_COMM_EXEC_*`, and `VSB_TOP_COMM_MB_MUX_OBS_*`.

Major visible macro groups:

- `SIO_PDR_*_CFG`: pad configuration for `MD3` through `MD7`, I2C SCL/SDA pins, VSYNC, SMA RX/TX, and I2S clock/data. These blocks expose `MODE`, `DRIVE`, `KEEP`, and `UIO` fields for each pad.
- `SIO_PDR_*_GPIO_FNC`: GPIO function select registers for GPIO, IRQ, MPEG transport-style pins (`MSTRT`, `MERR`, `MCLK`, `MVAL`, `MD0`-`MD7`), and SMA RX/TX, each exposing a 2-bit `SEL` field.
- `VSB_COMM_*` and `VSB_TOP_COMM_*`: execution state, mailbox, interrupt request/status/mask/stimulus, and mailbox observation/mux controls for the VSB block.
- `VSB_TOP_CKGN*`, `CYGN*`, and `SYNCCTRLWORD`: clock/carrier acquisition and tracking gains plus sync-control thresholds and enables.
- `VSB_TOP_MAINSMUP`, `EQSMUP`, `SYSMUXCTRL`, SNR thresholds, cycle/system-state observation, and small-notch control.
- `VSB_TOP_*SM*CTRL`: equalizer and system state-machine reset/training/RCA/DDM/AGC/CT control registers, with repeated fields for reset, training start, frame/cycle detection reset, DCRMV reset, equalizer-signal reset, clock freeze, bandwidth switching, and NCO timeout count enable.
- `VSB_TOP_EQCTRL`, `PREEQAGCCTRL`, `BEDETCTRL`, pre-equalizer AGC reference/ratio/truncation controls, coring selection, band-edge/carrier-frequency AGC controls, notch sweep bins/results/scales, and tap-reader controls.
- Measurement/status registers such as valid packet level, centroid delay, SNR, lock status, tap/correlation observation, current segment location, measurement period, symbol errors, error energy, slicer/BN fields, phase-lock accumulators, and DC-removal accumulators.
- `VSB_SYSCTRL_RAM0_*`: large numbered tables of FFE training/data lock ratios for RCA1/RCA2/DDM1/DDM2 and FIR train/RCA gain entries.
- `VSB_SYSCTRL_RAM1_*`: continuation of FIR RCA1 gains, RCA2 gains, DDM1/DDM2 gains, DFE lock ratios, combined DFE train/data gain fields, and final VSB RAM window aliases.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is declarative register ordering:

- The SIO section completes a pad and GPIO mux map before the VSB section begins.
- The VSB section progresses from coarse communication and interrupt control, to top-level acquisition/tracking controls, to status/measurement registers, then to RAM-backed coefficient tables.
- Repeated tables are manually expanded as numbered macros rather than represented by loops or arrays. Examples include 12-entry lock-ratio groups and 12-entry FIR gain groups.

Downstream code will impose runtime behavior by reading or writing these constants through the frontend register access layer. Typical usage is address selection via `__A`, mask/shift construction from `__M` and `__B`, and reset/default programming from `__PRE`. This header itself does not show the access functions, sequencing, polling, locking, or interrupt handling around those operations.

## State

No software state is allocated or mutated here. The macros describe hardware state in the DRX39xyJ SIO and VSB blocks:

- Pad state: per-pin mode, drive strength, keeper/pull behavior, UIO flag, and GPIO function selection for data, control, I2C, I2S, VSYNC, and SMA pins.
- VSB block lifecycle state: communication execution mode, mailbox contents, top-level execution mode, and interrupt request/status/mask/stimulus bits.
- Demodulator acquisition/tracking state: clock/carrier gain values, sync control words, SNR thresholds, state-machine update flags, state mux selection, and lock/unlock/tap-reader/segment-sync/MERSER interrupt bits.
- Equalizer and training state: equalizer state-machine reset/training/RCA/DDM controls, system state-machine reset/cycle/training/equalizer/AGC/CT controls, equalizer freeze/bypass/selection controls, pre-equalizer AGC settings, and coring/band-edge/notch controls.
- Measurement and diagnostic state: SNR, lock status, centroid delays, valid packet level, tap-read cycle, current segment location, symbol/error-energy counters, BN/slicer thresholds, phase/clock accumulators, and DC-removal accumulators.
- Coefficient and adaptation state: SYSCTRL RAM entries for FFE/DFE lock ratios and FIR training/data gains, including RCA1/RCA2/DDM1/DDM2 train and data variants.
- Memory window state: TCMEQ, FCPRE, and EQTAP RAM address aliases with exposed RAM word fields.

## Dependencies

This chunk depends on the surrounding `drxj_map.h` namespace for the beginning of the file, include guard, and preceding register-map families. The opening line range is not self-contained because it starts after the beginning of `SIO_PDR_MD3_CFG`; `SIO_PDR_MD3_CFG__A`, `__W`, `__M`, `__PRE`, and `MODE` field metadata are above line 11619.

The macros are intended to be consumed by driver code elsewhere in `drivers/media/dvb-frontends/drx39xyj/`, likely through generic register read/write helpers that understand the `__A`, `__W`, `__M`, `__B`, and `__PRE` convention. This chunk does not define those helpers and does not indicate whether a field is read-only, write-only, write-one-to-clear, latched, volatile, or timing-sensitive.

The VSB names imply dependence on ATSC/VSB demodulator concepts and hardware micro-architecture: state machines, carrier/clock tracking, AGC, equalization, notch detection, trellis/TCM equalizer RAM, feed-forward/feed-back equalizer taps, and training/data lock ratios. The file provides bit layout, but not the higher-level algorithms or valid programming sequences.

## Risks

- The chunk begins mid-register at `SIO_PDR_MD3_CFG_DRIVE__M`; processing this range in isolation can miss the address and upper metadata for `SIO_PDR_MD3_CFG`.
- Register-map macros are densely mechanical. Any accidental edit to an address, mask, width, bit offset, or preset value can silently program the wrong hardware field.
- Many repeated names differ only by number or by train/data/RCA/DDM suffix, for example `FFERCA1TRAINLKRATIO1` through `12`, `FFERCA1DATALKRATIO1` through `12`, `FIRDDM1GAIN*`, and `FIRDDM2GAIN*`. Copy/paste or code-generation drift is a high risk.
- Some field groups carry hardware sequencing implications not expressed in the header, especially resets, `STARTTRN`, freeze/bandwidth switches, NCO timeout counters, interrupt status/mask/stimulus fields, and mailbox execution controls.
- `__PRE` values are presented as constants but the chunk does not prove whether they are reset defaults, recommended initialization values, or generated presets; consumers must avoid assuming semantics beyond local driver convention.
- RAM windows at the end expose raw 12-bit or 16-bit word fields. Incorrect indexing or width handling in consumer code can corrupt equalizer/filter coefficient memory rather than a single scalar register.

## Unresolved Cross-Chunk References

- Lines before 11619 contain the start of `SIO_PDR_MD3_CFG` and all earlier SIO definitions. The full pad-map sequence and include guard cannot be reconstructed from this chunk alone.
- No lines follow this chunk; line 15055 closes the header with `#endif`. Therefore later VSB definitions are not missing, but higher-level user code remains outside this source file.
- Register access helpers, lock/polling behavior, and initialization sequences are unresolved because this header only defines constants.
- The exact meaning of enumerated values and preset values requires either the hardware documentation or driver code that applies these macros.
- Active use versus dead/generated-only definitions cannot be determined from the chunk. Cross-referencing consumer C files is needed to identify which SIO pins, VSB interrupts, state controls, and RAM tables are actually programmed.

