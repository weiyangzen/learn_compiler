# Research: sources/linux/drivers/rpmsg/qcom_glink_ssr.c

## Purpose
This file implements the GLINK subsystem restart cleanup protocol as an rpmsg driver. It sends `do_cleanup` messages when a Qualcomm remoteproc stop notification is broadcast and waits for matching `cleanup_done` responses.

## Important APIs and data structures
Protocol data is carried by `struct do_cleanup_msg` and `struct cleanup_done_msg`. Driver state lives in `struct glink_ssr`, which stores the rpmsg endpoint, notifier block, sequence number, and completion. The exported API is `qcom_glink_ssr_notify(const char *ssr_name)`, which invokes a blocking notifier chain shared by all probed SSR channels.

## Control flow
Probe allocates `struct glink_ssr`, initializes the completion, saves the default endpoint, registers a notifier block, and stores drvdata. When `qcom_glink_ssr_notify()` is called, each notifier increments its sequence number, rebuilds the completion, fills a `do_cleanup_msg`, sends it through `rpmsg_send()`, and waits up to one second. Incoming rpmsg callbacks validate message length, protocol version, response command, and sequence number before completing the wait. Remove unregisters the notifier.

## Dependencies
The file depends on the rpmsg core, GLINK rpmsg channel discovery, Linux notifier chains, completions, and Qualcomm remoteproc SSR notification plumbing via `<linux/remoteproc/qcom_rproc.h>`.

## Integration points
The rpmsg match table binds to the `"glink_ssr"` service. External Qualcomm remoteproc code calls the exported notifier function after a subsystem has stopped. The cleanup protocol runs over the probed rpmsg endpoint and uses the GLINK edge name passed in the notification payload.

## Risks
The one-second completion timeout is fixed and may be too short for a slow or wedged remote. `name_len` is set from `strlen(ssr_name)` while the name buffer is limited to 32 bytes via `strscpy()`, so the encoded length can exceed the copied payload length for long names. Sequence number validation prevents stale completions but also means unexpected response ordering is treated as an error.

## Test and build signals
Build requires rpmsg and Qualcomm GLINK support. Runtime signals include successful binding to `glink_ssr`, no "message too short" or "invalid sequence number" errors, and cleanup responses arriving before the timeout after `qcom_glink_ssr_notify()` calls.
