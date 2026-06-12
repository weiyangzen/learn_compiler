# Research: sources/linux/sound/soc/qcom/qdsp6/q6adm.c

## Purpose

This file implements the APR-based QDSP6 Audio Device Manager service. It opens and closes COPPs for AFE ports, reference-counts matching COPPs, maps ASM sessions to COPPs through ADM matrix routing, handles APR responses, and registers the `qcom,q6adm` APR driver.

## Important APIs/data structures

- `struct q6copp` stores one COPP's AFE port, local COPP index, DSP COPP id, topology/mode/rate/format metadata, APR result, reference count, wait queue, list node, and parent ADM pointer.
- `struct q6adm` stores the APR device, service info, per-port COPP bitmaps, COPP list/lock, command mutex, matrix-map result, and wait queue.
- `q6adm_apr_send_copp_pkt()` sends a COPP-scoped APR packet and waits for either the command opcode or an alternate response opcode.
- `q6adm_device_open()` and `q6adm_device_close()` build ADM open/close packets.
- `q6adm_open()`, `q6adm_close()`, `q6adm_get_copp_id()`, and `q6adm_matrix_map()` are exported to other QDSP6 audio components.
- `q6adm_callback()` handles `APR_BASIC_RSP_RESULT` and `ADM_CMDRSP_DEVICE_OPEN_V5`, updates result state, stores DSP COPP ids, and wakes waiters.
- `q6adm_probe()` initializes service state and populates child devices.

## Control flow

`q6adm_open()` first validates the port id and searches for a matching existing COPP. If found, it increments the refcount and returns it. Otherwise it allocates a free COPP index, links the object, initializes metadata, sends `ADM_CMD_DEVICE_OPEN_V5`, and waits for the DSP response. Matrix mapping constructs `ADM_CMD_MATRIX_MAP_ROUTINGS_V5`, resolves each local COPP index to a DSP COPP id, sends the packet, and waits for the matrix-map response. `q6adm_close()` drops a refcount; final release sends device close, clears the bitmap, removes the list node, and frees memory. The APR callback demultiplexes responses by token-derived port and COPP indexes.

## Dependencies

The file depends on Linux device, list, spinlock, mutex, kref, waitqueue, platform child population, and APR APIs. It depends on `q6afe_get_port_id()`, `q6dsp_map_channels()`, q6core service info, QDSP error codes, and constants from `q6adm.h`.

## Integration points

ADM integrates between ASM stream/session code and AFE port code. Its matrix map connects a session id to DSP COPP ids, while q6afe helpers translate logical port ids to AFE endpoint ids. Child platform devices are populated below the APR service node, allowing routing or DAI components to bind under `qcom,q6adm`.

## Risks

`q6adm_find_matching_copp()` ignores `channel_mode` in its equality test even though it receives the argument, so streams with same port/topology/mode/rate/bit width/app type but different channel layout may reuse a COPP unexpectedly. In `q6adm_matrix_map()`, an invalid `path` logs an error but continues with an uninitialized or previous `matrix_id`. Callback list iteration for basic open/close responses is not protected by the COPP list spinlock, while other paths mutate the list under the lock. Tokens only encode 8 bits of port and COPP indexes; assumptions must match `AFE_MAX_PORTS` and `MAX_COPPS_PER_PORT`.

## Test/build signals

Build signals include successful APR driver registration and resolution of q6afe/q6core/q6dsp helper symbols. Runtime signals include `qcom,q6adm` probe, successful ADM open responses with valid DSP COPP ids, matrix-map success, close success, and absence of `ADM copp cmd timedout`, `Invalid coppid`, or DSP error logs during playback/capture route setup.
