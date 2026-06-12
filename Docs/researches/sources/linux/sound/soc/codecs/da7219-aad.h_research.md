# Research: sources/linux/sound/soc/codecs/da7219-aad.h

## Purpose

`da7219-aad.h` is the internal header for the DA7219 accessory detection block. It gives `da7219-aad.c` and the main codec driver the AAD register map, bit masks, local constants, private state shape, and function prototypes needed to initialize, control, suspend, resume, and tear down jack detection.

## Important APIs and Data Structures

- Accessory-detection register definitions cover status, IRQ event/mask, and configuration registers from `DA7219_ACCDET_STATUS_A` through `DA7219_ACCDET_CONFIG_8`.
- Bitfield macros describe jack insertion/type/pin-order/micbias status, jack event bits, button press/release bits, IRQ masks, button configuration, debounce/rate fields, threshold fields, ADC averaging, pin/type force bits, and HP test state.
- `DA7219_AAD_REPORT_ALL_MASK` centralizes the ALSA jack bits managed by this block: mechanical, headset, lineout, and four button bits.
- `enum da7219_aad_event_regs` indexes the two bulk-read IRQ event bytes.
- `struct da7219_aad_priv` stores AAD runtime state: component, IRQ, ground-switch delay, micbias pulse parameters, button config, three work items, private workqueue, active jack pointer, suspend micbias flag, and inserted flag.
- Public internal entry points include `da7219_aad_jack_det()`, `da7219_aad_init()`, `da7219_aad_exit()`, `da7219_aad_probe()`, and PM-aware suspend/resume wrappers.

## Control Flow

The header does not execute logic, but it defines the state and register contract that controls the AAD flow. `da7219_aad_probe()` allocates `struct da7219_aad_priv`; `da7219_aad_init()` fills its component and workqueue fields and programs the register fields defined here; `da7219_aad_jack_det()` uses `DA7219_ACCDET_EN_MASK` and `DA7219_AAD_REPORT_ALL_MASK`; and the IRQ thread uses the event-register enum plus button/jack masks to convert hardware state to ALSA jack reports.

The `CONFIG_PM` guard makes suspend/resume no-ops for non-PM builds while preserving call sites in the main codec driver. This allows `da7219.c` to call AAD PM helpers unconditionally inside its own PM section.

## Dependencies

- Includes Linux timer and mutex headers, ASoC component/jack headers, and public DA7219 AAD platform definitions from `<sound/da7219-aad.h>`.
- Uses ALSA jack constants from `<sound/jack.h>` for report masks.
- Complements DA7219 core register definitions in `da7219.h`; AAD code often combines this header's registers with the main codec's PLL, micbias, HP, DAC, and tone-generator registers.

## Integration Points

- Included by both `da7219-aad.c` and `da7219.c`.
- The private structure is forward-declared in `da7219.h` and referenced by `struct da7219_priv`.
- The prototypes are the boundary between main codec lifecycle/jack callbacks and accessory detection implementation.
- The report mask and button count encode the ALSA-facing contract expected by machine drivers using `snd_soc_component_set_jack()`.

## Risks

- Several register and bit macros are tightly coupled to hardware documentation; any mismatch would affect IRQ clearing or jack/button reports.
- `DA7219_AAD_REPORT_ALL_MASK` defines the full state cleared on removal, so missing a future jack bit here would leave stale reports.
- The release button bit order is reversed relative to press masks, and the implementation relies on these exact mask definitions.
- Private state includes asynchronous work and IRQ ownership; changes to this struct must preserve teardown ordering in `da7219_aad_exit()`.
- The header comment says "DA7322 ASoC AAD Driver", which appears inconsistent with the DA7219 filename and symbols.

## Test and Build Signals

- The header is compile-checked through DA7219 codec builds.
- PM stubs should be covered by building with and without `CONFIG_PM`.
- Useful validation includes static checks for duplicate register definitions, ALSA jack bit coverage, and consistency between the event-register enum and `DA7219_AAD_IRQ_REG_MAX`.
- There are no standalone tests; hardware IRQ and jack-report behavior indirectly validate these definitions.
