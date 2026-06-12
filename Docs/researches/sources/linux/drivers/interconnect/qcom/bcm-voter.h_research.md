# Research: sources/linux/drivers/interconnect/qcom/bcm-voter.h

## Purpose
`bcm-voter.h` declares the public interface from Qualcomm RPMH interconnect providers to the BCM voter driver.

## Important APIs/Data Structures
It forward-exposes opaque `struct bcm_voter` handles through `of_bcm_voter_get()`, queues BCMs with `qcom_icc_bcm_voter_add()`, and flushes queued votes with `qcom_icc_bcm_voter_commit()`. It includes RPMH and TCS headers plus `icc-rpmh.h` for `struct qcom_icc_bcm`.

## Control Flow
There is no executable flow in the header. RPMH providers include it, obtain a voter from device tree, add changed BCMs, and commit the accumulated vote set.

## Dependencies
The header depends on Qualcomm command DB, RPMH, TCS, and the RPMH interconnect data structures.

## Integration Points
It is used by SoC descriptor files such as `eliza.c` and `glymur.c` indirectly through RPMH provider code, and by `bcm-voter.c` for implementation declarations.

## Risks
The voter type is opaque, which is good for encapsulation, but all callers must observe the add-then-commit protocol. Missing BCM voter Kconfig selection will produce unresolved symbols for RPMH providers.

## Test/Build Signals
Compilation of RPMH interconnect support validates this header. Runtime behavior is validated by successful BCM vote commits through `bcm-voter.c`.
