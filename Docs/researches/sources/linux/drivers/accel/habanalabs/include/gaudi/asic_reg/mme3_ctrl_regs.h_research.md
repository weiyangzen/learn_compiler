# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/mme3_ctrl_regs.h

## Purpose
This header is an auto-generated register map for the `MME3_CTRL` block. Functionally it serves the same role as `mme2_ctrl_regs.h`: it gives software the absolute register offsets needed to program an MME control engine, including tensor descriptors, AGU state, descriptor metadata, debug, and shadow banks. The main distinction visible in this file is the different base address range for the MME3 instance.

## Important APIs/Data Structures
The API surface is a flat set of `#define` register-address macros.

The internal structure mirrors `MME2_CTRL`:
- `mmMME3_CTRL_ARCH_*`: live descriptor image and high-level execution parameters.
- `mmMME3_CTRL_ARCH_TENSOR_{S,L,O}_*`: tensor geometry and iteration fields.
- `mmMME3_CTRL_ARCH_AGU_*`: source/local/output address-generation fields, separated into local and remote forms where applicable.
- `mmMME3_CTRL_ARCH_DESC_*`: descriptor metadata, sync-object fields, performance-event fields, padding, metadata AGU fields, and PCU saturation.
- `mmMME3_CTRL_SHADOW_{0..3}_*`: four shadow descriptor banks repeating the full descriptor image.
- Non-descriptor controls: `STATUS1`, `RESET`, `QM_STALL`, `SYNC_OBJECT_FIFO_TH`, `INTR_CAUSE`, `INTR_MASK`, `LOG_SHADOW`, `PROT`, `CS_DBG_*`, `AGU_SM_*`, `EZSYNC_OUT_CREDIT`, `QM_SLV_LBW_CLK_EN`.
- `mmMME3_CTRL_PCU_*`: rate-limiter and dummy-value controls.

The file’s strongest structural fact is duplication: the shadow banks replicate the live descriptor schema exactly, suggesting banked submission or context preloading.

## Control Flow
The implied control flow is the same as for `MME2_CTRL`:
1. Software prepares an execution image by writing tensor dimensions, strides, valid-element counts, AGU offsets, and descriptor metadata.
2. Programming can happen in the active `ARCH_*` registers or in one of four `SHADOW_n_*` banks for deferred use.
3. Runtime controls such as reset, protection, queue-manager stalling, and interrupt masking are managed around execution.
4. Hardware consumes the programmed bank and reports status, debug counters, and interrupts.
5. Software inspects `STATUS1`, interrupt state, AGU/debug counters, and shadow-selection state to confirm completion or diagnose errors.

The important control-flow inference is that MME3 is not represented as a different programming model; it is another instantiation of the same one.

## Dependencies
This is a pure register-definition header with no code dependencies beyond being included by MMIO-capable driver logic.

Its semantic dependencies inside the listed set are:
- the same MME descriptor programming model seen in `mme2_ctrl_regs.h`
- likely a matching queue-manager block, although no `mme3_qm` header is part of this work item

## Integration Points
- Queue submission path: `QM_STALL` and `QM_SLV_LBW_CLK_EN` show the control block’s coupling to a queue-manager/front-end path.
- Memory routing: local/remote AGU fields imply coordination with memory placement and interconnect routing.
- Synchronization/events: sync-object descriptors, EZSYNC credit, and performance-event fields connect this block to external scheduling or telemetry systems.
- Fault/debug flows: protection, interrupt, and debug counters expose the software-visible boundaries for error handling.
- Multi-instance software design: because the macro layout is effectively the same as MME2 with different base offsets, common driver code can likely parameterize over instance-specific headers.

## Risks
- Instance confusion: because `MME2_CTRL` and `MME3_CTRL` are structurally almost identical, using the wrong header would silently target the wrong hardware base.
- Bank-selection mistakes: shadow-bank naming repeats the live layout and can easily be confused in handwritten initialization code.
- Address split and local/remote split risks remain the same as on MME2.
- Generated-header assumptions: code that hardcodes offsets instead of symbolic macros would be especially dangerous when multiple instances share layout but differ in base address.

## Test/Build Signals
- Build signal: successful inclusion verifies macro availability, not runtime correctness.
- Cross-instance consistency signal: the near-isomorphism with `mme2_ctrl_regs.h` is itself a validation clue for the generator and for shared driver code.
- Runtime signal: the file contains enough status, interrupt, and debug registers to support bring-up tests that confirm the control image was accepted and consumed.
- Maintenance signal: any future divergence from the MME2 layout would be high-impact and worth explicit review because existing software is likely to depend on the shared structure.
