# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c

## Purpose
Implements DCN 4.0.1 DMUB hardware operations and a const register table. It largely mirrors DCN32-style boot/mailbox behavior while adding register-based inbox0/outbox0 message and interrupt helpers for newer DMUB command paths.

## Important APIs/Data Structures
The file exports `dmub_srv_dcn401_regs`, reset/load/window/mailbox/GPINT helpers, diagnostic capture, inbox0 scratch helpers, and register-mailbox APIs such as `dmub_dcn401_send_reg_inbox0_cmd_msg`, `dmub_dcn401_read_reg_inbox0_cmd_rsp`, and interrupt status/ack/enable helpers. It uses `union dmub_rb_cmd` as a 64-byte command payload and maps payload dwords into `DMCUB_REG_INBOX0_MSG0..14`.

## Control Flow
Reset sends STOP_FW and waits for scratch response/PWAIT before soft reset and mailbox cleanup. Backdoor load translates CW0/CW1 addresses using SOC FB info or VM registers, programs code windows, then releases secure reset. Register inbox send writes payload dwords up to `payload_bytes` and finally writes `DMCUB_REG_INBOX0_RDY` to trigger DMUB. Response reading reconstructs all 16 command dwords from response and message registers.

## Dependencies
Includes `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn401.h`, and generated `dcn_4_1_0_offset.h` / `dcn_4_1_0_sh_mask.h`. It uses fixed `DCN_BASE__INST0_SEG2` and generated segment constants for register table initialization.

## Integration Points
`dmub_srv.c` installs these callbacks for `DMUB_ASIC_DCN401`, including the register inbox/outbox helpers. Service-level `dmub_srv_reg_cmd_execute()` and `dmub_srv_cmd_get_response()` use these callbacks when register command mode is active or available.

## Risks
`static_assert(sizeof(*cmd) == 64)` protects command size, but payload byte interpretation must match firmware. The register inbox writes skip dword0 until the ready register, so ordering is significant. Interrupt ack toggling and default inbox-type policy are tightly coupled to service logic. Fixed base-segment use must match DCN401 hardware.

## Test/Build Signals
Build validates DCN401 generated register fields and command-size assumptions. Runtime signals include successful DMUB boot, regular inbox/outbox operation, register inbox command completion, response interrupt status/ack behavior, and register outbox ready/status flow.
