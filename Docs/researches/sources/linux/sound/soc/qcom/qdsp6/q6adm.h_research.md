# Research: sources/linux/sound/soc/qcom/qdsp6/q6adm.h

## Purpose

This header declares the public interface for the QDSP6 Audio Device Manager (ADM) wrapper. ADM manages COPP endpoints and matrix routing between ASM sessions and AFE ports in the legacy APR-based QDSP6 audio stack.

## Important APIs/data structures

- `ADM_PATH_PLAYBACK` and `ADM_PATH_LIVE_REC` identify playback and live-record paths.
- `MAX_COPPS_PER_PORT` limits COPP allocation per AFE port to eight entries.
- `NULL_COPP_TOPOLOGY` identifies the no-processing/default COPP topology.
- `struct route_payload` describes one session-to-port routing request: session id, number of COPPs, COPP indexes, and port ids.
- `struct q6copp` is forward-declared as an opaque handle returned by `q6adm_open()`.
- `q6adm_open()` opens or reuses a COPP for a port/path/rate/channel/topology/performance/app/acdb configuration.
- `q6adm_close()` drops a COPP reference and closes it when the last user releases it.
- `q6adm_get_copp_id()` returns the COPP index used in routing payloads.
- `q6adm_matrix_map()` sends ADM matrix routing for a session using a `route_payload`.

## Control flow

The caller opens a COPP with `q6adm_open()`, obtains its index with `q6adm_get_copp_id()`, builds a `route_payload`, and calls `q6adm_matrix_map()` to connect a session to one or more COPPs. When the stream is no longer needed, the caller invokes `q6adm_close()`.

## Dependencies

The header is intentionally small and depends only on standard kernel C types supplied by including contexts. Its implementation in `q6adm.c` depends on APR, q6afe, q6core, and q6dsp helpers.

## Integration points

ASM DAI/routing code can use this API to route streams through ADM to AFE ports. `route_payload` bridges ADM users with COPP handles by carrying both port ids and COPP indexes. Device hierarchy matters: implementation expects the provided child `dev` to have a parent containing `struct q6adm` driver data.

## Risks

The opaque `struct q6copp` keeps users from mutating internals, but callers must keep lifetime discipline: every successful open needs a close. `route_payload` uses fixed arrays sized by `MAX_COPPS_PER_PORT`; callers must set `num_copps` correctly. Invalid port ids or stale COPP indexes lead to matrix-map failures in the implementation.

## Test/build signals

Build signals include successful compilation of ADM users against the declared prototypes and constants. Runtime signals include successful COPP open, matrix map, and close sequences, with no ADM APR timeout or invalid COPP id logs.
