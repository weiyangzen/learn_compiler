# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_syscom_abi.h

## Purpose
This header defines the firmware ABI for syscom queue configuration and shared queue indices used by host/firmware message transport.

## Important APIs/Data Structures
- `SYSCOM_QUEUE_MIN_CAPACITY` defines the minimum queue capacity constant.
- `struct syscom_queue_params_config` carries a firmware-visible token array address, token size, and max capacity for one queue.
- `struct syscom_config_s` carries counts of output and input queues.
- Inline helpers return the queue-config array located immediately after `struct syscom_config_s` in a boot config allocation.
- `struct syscom_queue_indices_s` stores read/write indices shared with firmware.

## Control Flow
Host boot code allocates a boot config large enough for `syscom_config_s` plus per-queue configs, fills queue parameters and DMA addresses, and firmware later writes queue indices into the boot register area. Runtime syscom code uses those indices to exchange tokens.

## Dependencies
It includes `<linux/types.h>` and `ipu7_fw_common_abi.h` for `ia_gofo_addr_t`.

## Integration Points
`ipu7-boot.c` fills `syscom_context_config` and queue params. `ipu7-fw-isys.c` creates `syscom_queue_config` inputs based on ISYS queue topology. The local `ipu7-syscom` implementation consumes the indices and token arrays.

## Risks
The inline pointer arithmetic assumes queue params are packed directly after `syscom_config_s`; allocation size and layout must match exactly. Queue capacity or token-size mismatches cause firmware/host ring corruption.

## Test/Build Signals
Successful firmware boot and subsequent command/response token exchange are the primary runtime signals. Compile-time signal is availability of queue config helpers to boot/syscom code.
