# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_police.c

## Purpose
Programs Sparx5 service policers for PSFP flow-meter offload. It converts software rate and burst settings into SDLB hardware token and threshold registers.

## Important APIs/Data Structures
The public API is `sparx5_policer_conf_set()`. It accepts `struct sparx5_policer`, currently supporting `SPX5_POL_SERVICE`. `sparx5_policer_service_conf_set()` uses `struct sparx5_sdlb_group` to derive PUP token values and threshold scaling.

## Control Flow
For service policers, the code finds the SDLB group from `pol->group`, converts `pol->rate` from kbit/s to bit/s, computes current and max PUP tokens using `sparx5_sdlb_pup_token_get()`, computes burst threshold in units of group minimum burst, and writes `ANA_AC_SDLB_PUP_TOKENS`, `ANA_AC_SDLB_INH_CTRL`, and `ANA_AC_SDLB_THRES`.

## Dependencies
Depends on `sparx5_main_regs.h`, `sparx5_main.h`, device ops `get_sdlb_group()`, and SDLB conversion helpers from `sparx5_sdlb.c`.

## Integration Points
Called by `sparx5_psfp.c` when TC flower police actions are mapped to PSFP flow meters. SDLB group list insertion/removal is performed separately by PSFP through `sparx5_sdlb_group_add()` or `sparx5_sdlb_group_del()`.

## Risks
Unsupported policer types silently return success, which can hide missing hardware programming if new types are introduced without switch-case handling. Rate and burst validation mostly happens in TC flower, so direct callers must supply sane values.

## Test/Build Signals
Runtime signals are successful TC police offload, correct SDLB register values, and expected drop behavior for exceed traffic. Build signals include availability of SDLB helper prototypes and register field macros.
