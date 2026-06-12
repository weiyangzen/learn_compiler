# Research: sources/linux/drivers/clk/hisilicon/reset.h

## Purpose
Declares the HiSilicon reset-controller helper interface and provides stubs when `CONFIG_RESET_CONTROLLER` is disabled.

## Important APIs/Data Structures
Forward-declares `struct hisi_reset_controller` and the two exported helpers `hisi_reset_init()` and `hisi_reset_exit()`. The `#else` branch provides inline no-op stubs that let CRG drivers compile without reset-controller support.

## Control Flow
This is a declaration header. The only executable behavior is the compile-time-selected stub path returning `0` and doing nothing on exit when reset-controller support is absent.

## Dependencies
Depends on `struct platform_device` visibility from includers and on Kconfig symbol `CONFIG_RESET_CONTROLLER`.

## Integration Points
Included by CRG drivers and by `reset.c`. The stub contract simplifies callers by letting them invoke the same helpers regardless of configuration.

## Risks
The stub `hisi_reset_init()` returns `0`, which callers treat as failure in current CRG drivers, so builds without `CONFIG_RESET_CONTROLLER` effectively disable those CRG probes. That behavior is consistent with the code but easy to miss if someone expects graceful clock-only operation.

## Test/Build Signals
Compile-time behavior changes with `CONFIG_RESET_CONTROLLER`. Runtime relevance is mostly in negative testing: if reset support is disabled, CRG probe should fail early because `rstc` is null.
