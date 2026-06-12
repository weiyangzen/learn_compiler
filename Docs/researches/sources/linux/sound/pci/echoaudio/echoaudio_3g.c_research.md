# Research: sources/linux/sound/pci/echoaudio/echoaudio_3g.c

## Purpose
This file implements helper operations common to Echoaudio 3G cards, including ASIC loading/status, control-register writes, digital mode switching, S/PDIF bits, clock detection, sample-rate programming, and input-clock selection.

## Important APIs and Data Structures
Important functions are `check_asic_status()`, `get_frq_reg()`, `write_control_reg()`, `set_digital_mode()`, `set_spdif_bits()`, `set_professional_spdif()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, and `dsp_set_digital_mode()`. They operate on `struct echoaudio` fields such as `comm_page`, `asic_loaded`, `digital_mode`, `professional_spdif`, `non_audio_spdif`, `input_clock`, and `sample_rate`.

## Control Flow
ASIC load waits briefly, calls generic ASIC firmware loading, waits for hardware setup, checks box status, and initializes the control register on success. Control-register writes wait for handshake, compare requested values with current comm-page values unless forced, write updated values, clear handshake, and send the DSP vector. Digital mode changes validate no active pipes, call the DSP-specific mode setter, and when ADAT boundaries change they restore monitor/input/output mixer levels. Sample-rate programming chooses a clock code, sets S/PDIF bits, computes the frequency register, saves rate state, and writes control/frequency registers. External input clocks rewrite the clock bits and force register writes.

## Dependencies
It depends on Echoaudio 3G constants, firmware indexes, comm-page fields, and generic DSP helpers such as `wait_handshake()`, `send_vector()`, `load_asic_generic()`, and mixer/gain update helpers.

## Integration Points
`echo3g_dsp.c` forward-declares and uses these helpers during initialization and phantom-power operations. Generic controls in `echoaudio.c` call `set_digital_mode()`, `set_professional_spdif()`, `detect_input_clocks()`, and `set_input_clock()` based on feature macros.

## Risks
Changing digital mode is blocked when pipes are allocated, but control paths must hold the right locks around that state. ADAT mode rejects rates at or above 50 kHz. Clock compatibility changes may silently reset to internal clock and 48 kHz. Control-register updates depend on accurate comm-page shadow state.

## Test and Build Signals
Build signal is successful Echo3G module compilation. Runtime signals include successful ASIC load, correct Gina3G/Layla3G detection, working digital mode switch, S/PDIF professional mode, ADAT clock restrictions, and sample-rate changes reflected in hardware.
