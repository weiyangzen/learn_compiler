# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.h

## Purpose

`drxj.h` is the DRX-J specific interface header for the `drx39xyj` DVB frontend driver. It defines the public and internal configuration vocabulary used by the DRX-J demodulator layer: SCU command packets, control configuration IDs, AGC and pre-SAW settings, MPEG output settings, analog TV and OOB status containers, the main per-device extension state, carrier-frequency offset constants, revision identifiers, and helper macros.

The header does not implement demodulator operations. Its role is to make the DRX-J-specific state and configuration contracts available to the implementation and to any code that needs to pass typed configuration data through the generic DRX driver control paths.

## Important APIs/Data Structures

- `struct drxjscu_cmd` represents an SCU command transaction with a command code, parameter and result byte lengths, and `u16` parameter/result buffers.
- `enum drxj_cfg_type` defines DRX-J-specific configuration selectors starting at `DRXJ_CTRL_CFG_BASE` (`0x1000`). The selectors cover RF/IF/internal AGC, pre-SAW, AFE gain, symbol clock offset, Reed-Solomon and Viterbi/FEC counters, OOB status, smart antenna control, VSB miscellaneous state, packet-error reset, analog TV output/misc/equalizer/AGC status, MPEG output misc, hardware configuration, and OOB local oscillator power.
- `struct drxj_cfg_agc`, `enum drxj_agc_ctrl_mode`, `struct drxj_cfg_pre_saw`, and `struct drxj_cfg_afe_gain` are the primary tuning-control containers. They are keyed by `enum drx_standard` and carry hardware-range values such as AGC output levels, speed, RF takeover point, pre-SAW reference, and AFE gain.
- `struct drxj_agc_status`, `struct drxjrs_errors`, `struct drxj_cfg_vsb_misc`, and `struct drxj_cfg_oob_misc` provide readback/status payloads for AGC levels, Reed-Solomon error accounting, VSB symbol errors, and OOB lock-state diagnostics.
- MPEG output is modeled by `enum drxj_mpeg_output_clock_rate`, `enum drxj_mpeg_start_width`, and `struct drxj_cfg_mpeg_output_misc`, which control TEI handling, bit order, output clock rate, and start pulse width.
- Hardware and analog-TV configuration is represented by `enum drxj_xtal_freq`, `enum drxji2c_speed`, `struct drxj_cfg_hw_cfg`, `struct drxj_cfg_atv_misc`, `struct drxj_cfg_atv_equ_coef`, `enum drxj_coef_array_index`, `enum drxjsif_attenuation`, `struct drxj_cfg_atv_output`, and `struct drxj_cfg_atv_agc_status`.
- `struct drxj_data` is the central DRX-J extension state stored behind a demod instance's `my_ext_attr`. It tracks detected hardware capabilities, selected standard/modulation/frequency/bandwidth/mirroring, signal-quality measurement periods, host-interface settings, UIO pin modes, IQM shifter state, analog-TV shadows and output flags, QAM/VSB/ATV AGC and pre-SAW settings, version-list storage, smart-antenna state, OOB settings, MPEG output settings, symbol rate, pin-safe restore values, and audio data.
- `DRXJ_ATTR_BTSC_DETECT(d)` is an access macro that extracts `aud_data.btsc_detect` from the DRX-J extension state.
- Carrier offset constants (`DRXJ_NTSC_CARRIER_FREQ_OFFSET`, `DRXJ_PAL_SECAM_*_CARRIER_FREQ_OFFSET`, and `DRXJ_FM_CARRIER_FREQ_OFFSET`) define picture/sound-carrier-to-center-frequency conversions for applications that bypass tuner-module assistance.
- `DRXJ_TYPE_ID` identifies the DRX-J revision family, and `DRXJ_STR_OOB_LOCKSTATUS(x)` maps generic and OOB-specific lock states to diagnostic strings.

## Control Flow

This file contains no runtime control flow beyond preprocessor checks and expression macros. The only compile-time branch validates DAP addressing constraints: multi-master mode without long-address support is rejected with `#error`, because DRX-J operations such as read-modify-write, CRC reset, broadcast, and returning to single-master mode cannot be performed in short-address-only multi-master mode.

At runtime, control flow is implied by the data contracts. Caller code chooses a `drxj_cfg_type`, passes the matching payload structure, and the implementation interprets those typed payloads to configure AGC, pre-SAW, MPEG output, OOB, ATV, or hardware state. `struct drxj_data` is then the state carrier that lets operations preserve hardware capabilities, active channel settings, measurement configuration, shadow registers, and pin/output modes across open, configure, channel-change, status, and power-management sequences.

## Dependencies

`drxj.h` includes two local headers:

- `drx_driver.h` supplies common DRX types used throughout this header, including integer aliases, `bool`, `enum drx_standard`, `enum drx_modulation`, `enum drx_bandwidth`, `enum drx_mirror`, lock and power-mode constants, UIO modes, version structures, and audio storage.
- `drx_dap_fasi.h` supplies DAP/FASI configuration macros, including `DRXDAP_SINGLE_MASTER` and `DRXDAPFASI_LONG_ADDR_ALLOWED`, used by the compile-time addressing-mode check.

The header also depends on the surrounding kernel/DVB build environment for C type definitions and for consumers that allocate a demod instance with `my_ext_attr` pointing to a valid `struct drxj_data`.

## Integration Points

- Generic DRX control handling integrates with this header through `enum drxj_cfg_type`; the enum extends the control namespace from `DRXJ_CTRL_CFG_BASE` and assigns stable IDs to DRX-J-specific get/set operations.
- The DRX-J implementation integrates through `struct drxj_data`, which is the device-private state block that backs feature discovery, channel configuration, status reads, MPEG output behavior, ATV/OOB support, and audio-related state.
- Host-interface and DAP code integrates through `struct drxjscu_cmd` and the compile-time DAP guard, which ensure the low-level command/addressing assumptions match DRX-J hardware requirements.
- Tuner/channel-selection code uses the carrier offset constants when the caller supplies picture or sound carrier frequencies instead of the DRX-J center-frequency input expected by channel-setting operations.
- Diagnostic/status code can use `DRXJ_STR_OOB_LOCKSTATUS(x)` to render OOB lock states consistently with the DRX lock-state values.

## Risks

- Many fields encode hardware-specific ranges only in comments. Callers that fail to validate values before filling payloads may program invalid AGC, AFE, MPEG, ATV, or OOB settings.
- `struct drxj_data` is broad and stateful. Incorrect initialization or stale shadow fields can leak across standards, channel changes, power states, or output-mode changes.
- Several names preserve vendor-era spelling mistakes, such as `bit_reverse_mpeg_outout` and `disable_te_ihandling`. Renaming them casually would break consumers; duplicating them with corrected names could create divergent state unless carefully migrated.
- `DRXJ_ATTR_BTSC_DETECT(d)` assumes `d` and `d->my_ext_attr` are non-null and correctly typed as `struct drxj_data`; misuse causes unchecked pointer dereference and type confusion.
- The DAP compile-time guard depends on macros from `drx_dap_fasi.h`. Build configurations that override those macros must preserve the legal addressing-mode combination or compilation intentionally fails.
- OOB lock-state rendering is a macro expression rather than a function, so side-effecting arguments would be evaluated multiple times if the macro were changed or expanded incorrectly by callers.

## Test/Build Signals

- A basic build signal is successful preprocessing and compilation of any DRX-J translation unit that includes this header. The deliberate `#error` path should trigger only for the illegal combination `DRXDAP_SINGLE_MASTER == 0` and `DRXDAPFASI_LONG_ADDR_ALLOWED == 0`.
- ABI and integration stability can be checked by building the `drx39xyj` DVB frontend objects that consume this header, because the implementation should exercise the declared config IDs, payload structs, and `struct drxj_data` layout.
- Static checks should pay attention to enum/switch coverage for `enum drxj_cfg_type`, pointer assumptions around `DRXJ_ATTR_BTSC_DETECT`, and range handling for fields whose valid limits are documented only in comments.
- Runtime validation should cover channel setup across QAM, VSB, ATV/FM, NTSC, and OOB modes; MPEG output mode changes; AGC/pre-SAW configuration; OOB lock-status reporting; and power/pin-safe transitions that save and restore fields in `struct drxj_data`.
