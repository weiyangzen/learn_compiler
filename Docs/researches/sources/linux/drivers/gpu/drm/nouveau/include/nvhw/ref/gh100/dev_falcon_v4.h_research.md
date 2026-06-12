# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_falcon_v4.h

## Purpose
Defines GH100 Falcon v4 mailbox registers plus a hardware-configuration field controlling RISC-V boot ROM privilege lockdown.

## Important APIs/Data Structures
- Macro/register families: `NV_PFALCON_FALCON_MAILBOX0`, `NV_PFALCON_FALCON_MAILBOX1`, `NV_PFALCON_FALCON_HWCFG2`.
- Defines 9 non-guard macro entries in this header.

## Control Flow
Falcon firmware/boot code exchanges status through mailbox0/mailbox1 and may inspect or program the HWCFG2 RISC-V privilege lockdown field around secure boot or reset sequencing.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gh100` registers.
- Register/field families present: `NV_PFALCON_FALCON_MAILBOX0`, `NV_PFALCON_FALCON_MAILBOX1`, `NV_PFALCON_FALCON_HWCFG2`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
Mailbox values are firmware contracts and the lockdown bit is security-sensitive. Misprogramming can leave firmware unreachable or relax/overconstrain boot ROM privilege behavior.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
