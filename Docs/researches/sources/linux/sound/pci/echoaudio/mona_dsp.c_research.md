# Research: sources/linux/sound/pci/echoaudio/mona_dsp.c

## Purpose
This file implements Mona-specific DSP behavior, including DSP generation selection, dual ASIC loading, ASIC switching for 48/96 kHz operation, clock detection, sample-rate programming, input clock selection, and GML digital-mode hooks.

## Important APIs/Data Structures
Important functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `switch_asic()`, `set_sample_rate()`, `set_input_clock()`, and `dsp_set_digital_mode()`. It uses Mona DSP/ASIC firmware indexes, `device_id`, `asic_code`, `digital_mode`, `input_clock`, `status_clocks`, and `comm_page->control_register`.

## Control Flow
Initialization validates Mona subsystem IDs, sets supported clocks and digital modes, chooses 56301 or 56361 DSP firmware, and loads firmware. `load_asic()` loads the PCI-card 48 kHz ASIC for the active DSP generation, then loads the external ASIC, checks status, and writes a default 48 kHz internal S/PDIF RCA control register. `set_sample_rate()` chooses 48 or 96 kHz ASICs based on rate, temporarily drops the spinlock to load new ASIC code, then writes GML clock bits. `set_input_clock()` similarly switches ASICs for S/PDIF or word double-speed clocks.

## Dependencies
This file depends on shared GML helpers, generic DSP firmware/ASIC helpers, firmware indexes from `mona.c`, and Echo clock/digital constants. It assumes callers follow the lock expectations noted by explicit `spin_unlock_irq()` and `spin_lock_irq()` around sleeping ASIC loads.

## Integration Points
`echoaudio_gml.c` calls `dsp_set_digital_mode()` here. The common Echoaudio state restore, clock controls, and mixer logic use the functions in this file. The wrapper's firmware table supplies all DSP and ASIC variants.

## Risks
ASIC switching while handling locks is the main risk. ADAT mode cannot use 96 kHz ASIC state and may force a 48 kHz reset. Device-generation-specific firmware indexes must stay consistent or Mona hardware will fail during load.

## Test/Build Signals
Build the Mona module. Runtime signals include correct 56301/56361 firmware selection, successful PCI and external ASIC loading, 48/96 ASIC switching on sample-rate and clock changes, and stable digital mode transitions.
