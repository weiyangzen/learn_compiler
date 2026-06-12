# Research: sources/linux/net/smc/smc_llc.h

## Purpose

`smc_llc.h` declares SMC-R Link Layer Control constants and internal APIs. It defines LLC message types, wait timings, delete reason codes, flow helpers, and the functions used by core SMC-R code to manage link reconfiguration and rkey exchange.

## Important APIs/data structures

- `enum smc_llc_reqresp` distinguishes request and response sends.
- `enum smc_llc_msg_type` lists SMC v1 and v2 LLC message type values.
- `smc_link_downing()` atomically transitions a link from active to inactive.
- Delete reason code macros encode lost path, operator/program termination, protocol violation, no asymmetric link needed, unknown link, and unknown link group.
- Inline helpers `smc_llc_usable_link()` and `smc_llc_set_termination_rsn()` are used during cleanup and error handling.
- Function declarations cover transmit APIs, link/group lifecycle, rkey flows, flow state, add/delete link processing, and LLC initialization.

## Control flow

The header itself only supplies inline selection and state-setting helpers. `smc_llc_usable_link()` scans the link array for the first usable link. `smc_llc_set_termination_rsn()` stores the first termination reason and preserves it against later overwrites. The rest of the control flow is implemented in `smc_llc.c`.

## Dependencies

The header includes `smc_wr.h`, which brings in work request types and the core link definitions needed by the declarations.

## Integration points

- Implemented by `smc_llc.c`.
- Called heavily by `smc_core.c` during link group creation, link teardown, link failover, remote rkey handling, and shutdown.
- Uses link state definitions from `smc_core.h` through included dependencies.

## Risks

- `smc_link_downing()` only transitions from `SMC_LNK_ACTIVE`; callers must handle activating or inactive links separately.
- `smc_llc_usable_link()` returns the first usable link, not necessarily a sendable one, so callers that transmit must still validate sendability or rely on send helpers.
- Termination reason is first-writer-wins, which preserves root cause but can hide later errors in logs.

## Test/build signals

- Compile users should resolve all LLC APIs and constants with WR/core headers.
- Runtime tests should verify link-down transitions are one-shot and delete reason propagation appears in link-delete messages.
