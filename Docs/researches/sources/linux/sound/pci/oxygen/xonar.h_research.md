# Research: sources/linux/sound/pci/oxygen/xonar.h

## Purpose
This header defines shared Asus Xonar model support used by Virtuoso-family board files, including generic GPIO/output helpers, CS53x1 ADC helpers, GPIO mixer helpers, model resolver prototypes, and HDMI helper prototypes.

## Important APIs/Data Structures
`struct xonar_generic` stores anti-pop delay, output-enable GPIO, external power GPIO/register metadata, and cached power state. `struct xonar_hdmi` stores five HDMI command parameters. Public helpers include output enable/disable, external-power initialization, CS53x1 setup/rate programming, GPIO bit switch get/put callbacks, model resolver declarations, and HDMI helper declarations.

## Control Flow
This header declares cross-file control paths. Virtuoso model files populate `struct oxygen_model` callbacks with functions implemented in `xonar_lib.c`, `xonar_hdmi.c`, and model-specific files. `virtuoso.c` invokes the resolver prototypes.

## Dependencies
It includes `oxygen.h` for the core driver structures and PCM channel IDs. The function prototypes depend on ALSA control and PCM parameter types through forward declarations from included headers.

## Integration Points
This is the shared interface between `virtuoso.c`, Xonar PCM179x models, CS43xx models, HDMI support, and common Oxygen code.

## Risks
`struct xonar_generic` is assumed to be the first field of several larger model-data structs so generic helpers can cast `chip->model_data`. Reordering those structures in consumers would break helper behavior.

## Test/Build Signals
Build signals include no prototype mismatches among Xonar files. Runtime signals include working GPIO controls, external power interrupts, CS53x1 rate changes, and HDMI setup on relevant cards.
