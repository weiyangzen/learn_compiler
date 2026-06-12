# Research: sources/linux/drivers/media/common/b2c2/flexcop-fe-tuner.c

## Purpose
This file attaches and configures DVB frontends/tuners for B2C2 FlexCop-based cards across multiple SkyStar, AirStar, and CableStar revisions. It also provides shared satellite control helpers for voltage, tone, DiSEqC, sleep, and firmware requests.

## Important APIs/Data Structures
Important helpers include `flexcop_fe_request_firmware`, `flexcop_set_voltage`, `flexcop_set_tone`, DiSEqC send routines, card-specific attach functions, and exported `flexcop_frontend_init`/`flexcop_frontend_exit`. It defines frontend configuration structures for MT312, STV0299, S5H1420/ITD1000, CX24123/CX24113, MT352, BCM3510, NXT200X, LGDT330X, STV0297, and CX24120 paths when reachable.

## Control Flow
`flexcop_frontend_init` iterates a table of card names and attach callbacks until one succeeds. Each attach path uses the FlexCop I2C adapters to attach demodulators and tuners, then customizes frontend ops for voltage, tone, sleep, DiSEqC, or tuner operations. If no frontend attaches, initialization fails. Exit detaches the frontend.

## Dependencies
The file depends on many DVB frontend/tuner modules, guarded by `IS_REACHABLE(CONFIG_DVB_...)`. It depends on FlexCop I2C adapters, register access helpers, firmware loading, and DVB frontend operation structures.

## Integration Points
It is linked into `b2c2-flexcop.o` and called from the common FlexCop device initialization path declared in `flexcop-common.h`. Bus-specific drivers benefit from the common frontend attach logic after I2C setup.

## Risks
Attach behavior is highly configuration-dependent: unavailable frontend modules compile attach functions to `NULL`. Card detection is trial-based, so I2C probing failures can select no frontend. Satellite voltage/tone/DiSEqC timing manipulates hardware control bits and sleeps, making regressions hardware-visible.

## Test/Build Signals
Build success depends on reachable DVB frontend headers and selected modules. Runtime signals include an attached frontend matching board revision, successful tuner attach, firmware load callbacks when needed, working voltage/tone/DiSEqC operations, and a clean detach in `flexcop_frontend_exit`.
