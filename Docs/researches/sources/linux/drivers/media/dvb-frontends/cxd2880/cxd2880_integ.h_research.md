# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.h

## Purpose
Declares integration-layer initialization and cancellation APIs for the CXD2880 tuner-demod stack.

## Important APIs/Data Structures
Defines init polling constants: `CXD2880_TNRDMD_WAIT_INIT_TIMEOUT` at 500 ms, `CXD2880_TNRDMD_WAIT_INIT_INTVL` at 10 ms, and `CXD2880_TNRDMD_WAIT_AGC_STABLE` at 100 ms. Declares `cxd2880_integ_init()`, `cxd2880_integ_cancel()`, and `cxd2880_integ_check_cancellation()`.

## Control Flow
No runtime logic is in the header. The declared implementation sequences low-level init, polls internal CPU status, and exposes cancellation state through the `cxd2880_tnrdmd` object.

## Dependencies
Includes `cxd2880_tnrdmd.h` because all functions operate on `struct cxd2880_tnrdmd`.

## Integration Points
Frontend initialization and scan/tune orchestration can use these helpers rather than directly managing internal CPU polling and cancellation.

## Risks
The constants encode timing assumptions for the chip. Too-short timeouts can fail slow hardware; too-long polling can delay probe or tune operations.

## Test/Build Signals
Compile coverage requires `struct cxd2880_tnrdmd` visibility. Runtime signals are reliable init completion and cancellation returning `-ECANCELED` when requested.
