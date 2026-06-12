# Research: sources/linux/arch/m68k/mac/macboing.c

## Purpose
This file implements the Macintosh bell/beep path for m68k systems, using the Apple Sound Chip or machine-specific variants to generate the console “boing”.

## Important APIs/Data Structures
The main public API is `mac_mksound(unsigned int freq, unsigned int length)`. Important state includes `mac_asc_inited`, the 0x800-byte `mac_asc_wave_tab` triangular wavetable, the MMIO pointer `mac_asc_regs`, timer `mac_sound_timer`, bell duration/phase tracking variables, and the function pointer `mac_special_bell`. Private helpers are `mac_init_asc()`, `mac_nosound()`, `mac_quadra_start_bell()`, `mac_quadra_ring_bell()`, and the placeholder `mac_av_start_bell()`.

## Control Flow
On first use, `mac_mksound()` lazily calls `mac_init_asc()`, which selects machine-specific behavior from `macintosh_config->ident`, adjusts MMIO base or sample rate for certain models, chooses a special bell routine, and builds the wavetable. The common path currently returns immediately if `mac_special_bell` is `NULL`, otherwise it dispatches to the special handler. For Quadra/EASC hardware, `mac_quadra_start_bell()` initializes phase state, programs control registers, swaps the timer callback to `mac_quadra_ring_bell()`, and schedules periodic refills. `mac_quadra_ring_bell()` streams samples from the triangular wavetable into the device until duration expires, then disables the relevant mode bit. The plain `mac_nosound()` path just clears `ASC_ENABLE`.

## Dependencies
Dependencies are `macintosh_config` for model classification, ASC register offsets from `<asm/mac_asc.h>`, Linux timer APIs, and the machine callback installation in `config.c` under `CONFIG_INPUT_M68K_BEEP`.

## Integration Points
`config.c` exposes `mac_mksound` through `mach_beep`, making this file the architecture-specific implementation behind generic beep requests. It also directly touches board-specific MMIO ranges for different Macintosh models.

## Risks
The logic is incomplete and somewhat contradictory: the generic simple-ASC code path is effectively bypassed because `mac_mksound()` returns early when `mac_special_bell == NULL`, even though later code seems intended to handle non-special machines. AV support is an explicit stub. The code also manipulates timers and MMIO registers directly under local IRQ masking, so races or wrong model classification could easily produce hangs or silent hardware misuse.

## Test/Build Signals
Build signal: successful compilation when `CONFIG_INPUT_M68K_BEEP` is enabled or disabled elsewhere. Runtime signals are audible beep generation on supported models, lack of timer leaks, and correct MMIO access on IIfx/Quadra-class hardware.
