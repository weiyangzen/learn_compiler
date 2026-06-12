# Research: sources/linux/drivers/media/platform/allegro-dvt/allegro-mail.c

## Purpose
This file serializes Allegro MCU mailbox messages to firmware word arrays and decodes firmware responses back into typed kernel structures. It also encodes the channel configuration blob used during `CREATE_CHANNEL`.

## Important APIs/Data Structures
The exported APIs are `msg_type_name()`, `allegro_encode_config_blob()`, `allegro_decode_config_blob()`, `allegro_encode_mail()`, and `allegro_decode_mail()`. It works with `create_channel_param`, all `mcu_msg_*` request/response structures, firmware versions `MCU_MSG_VERSION_2018_2` and `MCU_MSG_VERSION_2019_2`, and bitfield helpers `FIELD_PREP()`/`FIELD_GET()`.

## Control Flow
Request flow starts with a typed message, switches on `header.type`, writes body words after `dst[1]`, then writes a combined type/length header into `dst[0]`. Channel creation separately packs a version-sensitive configuration blob. Decode flow extracts the response type from `src[0]`, advances past the header, then switches to the matching decoder for init, create, destroy, or encode-frame responses.

## Dependencies
The code depends on Linux bitfield helpers, errno values, string formatting, V4L2 pixel format constants, and `allegro-mail.h`. It is consumed by `allegro-core.c` mailbox read/write routines.

## Integration Points
`allegro-core.c` calls this file before writing command SRAM mailboxes and after reading status SRAM mailboxes. The firmware version chosen from firmware sizes controls conditional fields such as 2019.2 encoder-buffer settings, external config-blob addressing, extra encode-frame fields, and response tail words.

## Risks
This is firmware ABI glue, so off-by-one word counts or wrong version branches can make the MCU reject commands or corrupt decoded state. `allegro_encode_mail()` returns negative errors for unsupported message types, but callers must avoid writing those values as sizes. `allegro_decode_mail()` trusts the caller to provide a large enough response object and source buffer.

## Test/Build Signals
Compile coverage comes through `CONFIG_VIDEO_ALLEGRO_DVT`. Runtime signals are successful firmware initialization, channel creation with expected internal/reference buffer counts, and encode responses with valid buffer handles, partition offsets, tile counts, and error codes.
