# Research: sources/linux/drivers/crypto/cavium/cpt/cpt_hw_types.h

## Purpose
- Describes the hardware-visible CPT instruction, result, and register bitfield layouts used by both PF and VF code.

## Important APIs/Data Structures
- `enum cpt_comp_e` defines completion codes returned in `CPT_RES_S`.
- `union cpt_inst_s` and `union cpt_res_s` are the core command/response formats written to and read from DMA memory.
- `union cptx_pf_constants`, `union cptx_pf_qx_ctl`, `union cptx_vqx_saddr`, `union cptx_vqx_doorbell`, `union cptx_vqx_done*`, and related unions model the PF/VF CSRs programmed by the driver.

## Control Flow
- Header-only, declarative file: the runtime control flow lives in PF/VF code that fills these unions, writes them to hardware, and interprets the readback fields.
- The file’s value is in the exact bit positions and comments documenting register semantics.

## Dependencies
- Includes `cpt_common.h` for shared types and register-access context.
- Uses kernel endian bitfield conventions through `__BIG_ENDIAN_BITFIELD`.

## Integration Points
- PF startup logic uses the PF constants, BIST, and queue-control unions.
- VF queue management and interrupt handling use the VQ control, doorbell, done, and misc-interrupt unions.
- Request submission code writes `union cpt_inst_s` and polls/completes through `union cpt_res_s`.

## Risks
- Bitfield layout is architecture-sensitive; the BE/LE branches must match the hardware storage model exactly.
- The instruction/result comments document alignment and sign-extension assumptions that callers must respect when filling DMA addresses.

## Test/Build Signals
- Build signal: PF and VF sources compile only if these unions expose the expected field names.
- Runtime signal: queue enablement, interrupt coalescing, and request completion all rely on these layouts matching the hardware spec.
