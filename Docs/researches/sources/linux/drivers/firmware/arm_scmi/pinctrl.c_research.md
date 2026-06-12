# Research: sources/linux/drivers/firmware/arm_scmi/pinctrl.c

## Purpose

`pinctrl.c` implements the SCMI Pinctrl protocol. It discovers pin, group, and function counts; lazily retrieves names and associations; exposes mux, settings get/configure, and pin request/free operations; and caches protocol metadata for SCMI pinctrl client drivers.

## Important APIs/Data Structures

- `struct scmi_pinctrl_info` stores global counts and arrays of pins, groups, and functions.
- `struct scmi_group_info`, `struct scmi_function_info`, and `struct scmi_pin_info` cache names, present flags, and association arrays.
- Wire structs model protocol messages for protocol attributes, selector attributes, list associations, settings get/configure, and request/release.
- `pinctrl_proto_ops` exports `count_get`, `name_get`, `group_pins_get`, `function_groups_get`, `mux_set`, settings get/all/configure, `pin_request`, and `pin_free`.
- Iterator private structs drive common SCMI iterator use for associations and multi-part settings reads.

## Control Flow

Initialization queries protocol attributes, validates that at least one pin exists, allocates arrays for pin/group/function caches, and stores private state on the protocol handle. Names and associations are fetched lazily: group and function info calls query selector attributes, optionally request extended names, allocate association arrays, then run `PINCTRL_LIST_ASSOCIATIONS` with the common iterator. Pin info fetches selector attributes and name only.

Settings reads validate selector type and id, then use `PINCTRL_SETTINGS_GET`. Single-config reads request one config type; all-config reads iterate chunks using returned/remaining counts and skip-config fields. Settings configure validates inputs and chunks outgoing config pairs according to the core max message size before sending repeated `PINCTRL_SETTINGS_CONFIGURE` messages.

Mux selection sends `PINCTRL_SETTINGS_CONFIGURE` with the function-select bit set for a group selector. Pin request/free share `scmi_pinctrl_request_free()`, which validates type/cmd/id and treats `-EOPNOTSUPP` as success to tolerate platforms that do not implement ownership operations.

Deinitialization frees lazily allocated group pin arrays and function group arrays because those use plain `kmalloc_array()` rather than devm allocation.

## Dependencies

This file depends on kernel bitfield/endian helpers, memory allocation, string helpers, module support, public SCMI pinctrl protocol types from `linux/scmi_protocol.h`, and local `common.h`/`protocols.h`. It uses common SCMI helpers for max message size, extended names, and iterated responses.

## Integration Points

- Registered by `driver.c` via `scmi_pinctrl_register()`.
- Exposes `struct scmi_pinctrl_proto_ops` to the SCMI pinctrl frontend/client.
- Uses `driver.c` iterator helpers for multi-response association and settings commands.
- Uses `driver.c` extended-name helper when selector attributes advertise extended names.
- Deinit is called by the SCMI core when the last protocol user releases the instance.

## Risks

- Lazy cache population is not explicitly locked in this file. Concurrent callers for the same uncached group/function/pin can race allocation and `present` updates unless upper layers serialize access.
- Association array allocations use plain `kmalloc_array()` and require the protocol deinit path to run for cleanup.
- `configs_in_chunk` depends on `max_msg_size` being larger than the fixed settings header; a too-small transport max message size could make chunking invalid.
- The list association array stores 16-bit protocol values into `u32` arrays; selector ids beyond 16 bits would be truncated by firmware response format.
- `PINCTRL_REQUEST`/`PINCTRL_RELEASE` returning `-EOPNOTSUPP` is ignored, which is intentional compatibility behavior but can hide missing ownership enforcement.
- Invalid firmware counts or zero-element groups/functions cause errors during lazy fetch, potentially surfacing late in client probe rather than protocol init.

## Test/Build Signals

- Build coverage requires the SCMI Pinctrl protocol and public pinctrl SCMI protocol definitions.
- Runtime signals include initialization warning for zero pins, group/function zero-element errors, and SCMI command failures during lazy name/association lookups.
- Useful tests include name retrieval for all selector types, extended-name fallback, multi-chunk association/settings responses, settings configure chunking at small max message sizes, mux set, request/free with unsupported firmware commands, and deinit after lazy allocations.
