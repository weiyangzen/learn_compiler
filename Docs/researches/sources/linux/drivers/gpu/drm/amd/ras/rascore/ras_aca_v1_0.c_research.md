# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.c

## Purpose

This file implements ACA v1.0 bank matching and parsing rules for rascore. It decodes MCA register fields, identifies UMC/GFX/SDMA/MMHUB/XGMI banks, classifies CE/UE/DE errors, and exports the v1.0 block-info table used by generic ACA code.

## Important APIs/Data Structures

- `ras_aca_func_v1_0` is the exported `struct ras_aca_ip_func` with the ACA v1.0 block-info list.
- `struct ras_aca_hwip` and `aca_hwid_mcatypes[]` map ACA hardware IDs to MCA types.
- Block descriptors include `aca_v1_0_umc`, `aca_v1_0_gfx`, `aca_v1_0_sdma`, `aca_v1_0_mmhub`, and `aca_v1_0_xgmi`.
- Static helpers include `aca_decode_bank_info()`, block matchers, UMC CE/UE/DE classifiers, UMC/default/XGMI parsers, and `aca_block_info_v1_0[]`.

## Control Flow

- Generic ACA code calls a block's match function to decide whether a dumped bank belongs to that RAS block.
- Parsing reads decoded status/IPID/misc/syndrome fields, determines error type, updates the provided ECC info, and returns whether the bank represents a relevant error.
- UMC parsing has specialized logic for deferred, uncorrectable, and correctable memory errors; XGMI/default parsing use block-appropriate status rules.
- The exported IP function table supplies all v1.0 block descriptors to `ras_aca_sw_init()`.

## Dependencies

- Depends on field extraction macros from `ras_aca_v1_0.h`, generic ACA structures from `ras_aca.h`, and rascore context for poison/error behavior.
- Depends on hardware-defined MCA IPID/status/misc encodings for ACA v1.0.
- Uses RAS block IDs and error type enums from `ras.h`.

## Integration Points

- Selected by `ras_aca.c` when the manager config sets ACA IP version 1.0.
- Provides the parser behind command-visible ECC counts and RAS event/log generation.
- Integrates MP1 MCA bank dumps with rascore's block-level error model.

## Risks

- Hardware field decoding is bit-exact; incorrect masks, hardware IDs, or MCA type values misclassify errors.
- UMC CE/UE/DE classification affects reset and bad-page behavior, so parser drift can have high operational impact.
- Matching functions must be mutually coherent; overlapping matches could double count banks or choose the wrong parser.

## Test/Build Signals

- Build signal: links `ras_aca_func_v1_0` with generic ACA code.
- Runtime signal: injected or real ACA v1.0 errors decode into the expected block and CE/UE/DE count.
- Failure signal: unknown blocks, missing ECC increments, or wrong fatal/poison classification indicate parsing mismatch.
