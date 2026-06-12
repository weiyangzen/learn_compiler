# Research: sources/linux/include/soc/qcom/tcs.h

## Purpose
This header defines Trigger Command Set data structures and helpers for Qualcomm RPMh communication. It describes resource request commands, grouped TCS requests, RPMh state targets, and Bus Clock Manager command encoding.

## Important APIs/Data Structures
`MAX_RPMH_PAYLOAD` limits command payloads to 16. `enum rpmh_state` names sleep, wake-only, and active-only resource states. `struct tcs_cmd` contains `addr`, `data`, and `wait`. `struct tcs_request` groups state, completion behavior, number of commands, and a command array. BCM helper masks include `BCM_TCS_CMD_COMMIT_MASK`, `VALID_MASK`, `VOTE_X_MASK`, and `VOTE_Y_MASK`; `BCM_TCS_CMD()` encodes a BCM command using `u32_encode_bits()`.

## Control Flow
Clients fill `tcs_cmd` arrays, optionally wrap them in `tcs_request`, and pass them to RPMh APIs declared in `rpmh.h`. BCM clients use `BCM_TCS_CMD()` to pack commit, valid, and X/Y votes into the command data word.

## Dependencies
It includes `<linux/bitfield.h>` for `u32_encode_bits()` and `<linux/bits.h>` for `BIT()`/`GENMASK()`.

## Integration Points
This is the shared command payload contract between RPMh clients and RPMh transport code. It integrates with Command DB resource addresses and RPMh write APIs.

## Risks
The command address format and wait semantics must match RPMh expectations. The comment notes `wait` is meaningful for active-only batched transfers; misuse may create unnecessary waits or missing completion guarantees. Vote fields are fixed width and can truncate oversized values.

## Test/Build Signals
Build signals include RPMh and BCM users compiling with bitfield helpers. Runtime signals include correct command packing, accepted TCS requests, expected wait behavior, and successful BCM vote aggregation.
