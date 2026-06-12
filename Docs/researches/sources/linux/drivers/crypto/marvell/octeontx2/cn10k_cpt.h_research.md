# Research: sources/linux/drivers/crypto/marvell/octeontx2/cn10k_cpt.h

## Purpose
Defines CN10K-specific CPT helper types and exported APIs, especially for hardware context headers, completion-code extraction, and LMTST/context helper entry points.

## Important APIs/Data Structures
- `union cn10k_cpt_hw_ctx` models the hardware context header format.
- `struct cn10k_cpt_errata_ctx` stores the allocated context buffer and tagged DMA pointer used by errata workarounds.
- Inline helpers `cn10k_cpt_get_compcode()`, `cn10k_cpt_get_uc_compcode()`, `otx2_cpt_get_compcode()`, and `otx2_cpt_get_uc_compcode()` abstract result layout differences between CN10K and older parts.
- Declares LMTST init/free helpers, context init/flush helpers, and `cptvf_hw_ops_get()`.

## Control Flow
- This header is declarative, but its inline accessors are used at request-completion time to decode results correctly for different hardware generations.
- The exported prototypes define the lifecycle implemented in `cn10k_cpt.c`.

## Dependencies
- Includes the shared OcteonTX2 CPT header plus PF/VF definitions.

## Integration Points
- Provides the type-safe boundary between generic OcteonTX2 code and CN10K-specific send/completion/context behavior.

## Risks
- Result-layout selection is subtle; using the wrong compcode accessor for a platform would misinterpret hardware completion status.
- The context header definition is tiny but hardware-visible, so bitfield changes must be treated as ABI changes.

## Test/Build Signals
- Build signal: consumers of the CN10K helper APIs compile against this header.
- Runtime signals include valid completion decoding across OTX2 versus CN10K systems and correct context workaround behavior on affected devices.
