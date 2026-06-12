# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_isp_states.h

## Purpose
This generated header defines state block IDs and memory-offset layout for ISP kernels with persistent state.

## Important APIs/Data Structures
`enum ia_css_state_ids` names AA, CNR, CNR2, DP, DE, TNR, REF, and YNR states. `struct ia_css_state_memory_offsets` separates VMEM state blocks from DMEM state blocks. With `IA_CSS_INCLUDE_STATES`, it declares `ia_css_kernel_init_state[]`.

## Control Flow
There is no local execution, but the enum order controls the function table in `ia_css_isp_states.c`. The header enables kernel host state prototypes by defining `IA_CSS_INCLUDE_STATES` before including selected kernel headers.

## Dependencies
It includes host headers for AA, CNR, CNR2, DE, DP, REF, TNR, YNR, DPC2, and EED1_8 state support, plus `ia_css_stream.h` and `ia_css_binary.h` when table declarations are enabled.

## Integration Points
Binary metadata embeds these offsets under `mem_offsets.offsets.state`, and stream/binary initialization uses the table to prepare firmware state memory.

## Risks
Generated enum/layout drift is the main risk. Including many kernel host headers from this one header can also amplify build breakage when a kernel state helper changes.

## Test/Build Signals
Compilation of `ia_css_isp_states.c` validates declarations. Runtime stream-start tests that exercise stateful kernels are the main behavioral signal.
