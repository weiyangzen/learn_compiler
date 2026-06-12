# Research: sources/linux/drivers/media/usb/as102/as10x_cmd_cfg.c

## Purpose
This file implements AS10x configuration commands for firmware context get/set, eLNA mode changes, and context-specific response parsing.

## Important APIs/data structures
Public functions are `as10x_cmd_get_context()`, `as10x_cmd_set_context()`, `as10x_cmd_eLNA_change_mode()`, and `as10x_context_rsp_parse()`. They use the `context` and `cfg_change_mode` members of `struct as10x_cmd_t`.

## Control flow
Context get/set commands build a `CONTROL_PROC_CONTEXT` request, set the context tag and request type, and transfer it through `adap->ops->xfer_cmd`. Context responses are parsed by `as10x_context_rsp_parse()` because their payload shape differs from the common response. eLNA mode changes build `CONTROL_PROC_ELNA_CHANGE_MODE` and use the common response parser.

## Dependencies
The file depends on the AS10x command ABI, the shared bus adapter, endian helpers, and the low-level transfer operation supplied by USB transport.

## Integration points
`as102_drv.c` uses `as10x_cmd_set_context()` in stream control to configure eLNA behavior before turning the receiver on. These helpers are also available for other AS10x configuration users.

## Risks
No internal locking is done; callers must hold `bus_adap.lock`. The context response format is special, so accidentally using `as10x_rsp_parse()` for context commands would read the wrong fields. Context values are treated as 32-bit values.

## Test/build signals
Build success validates command union fields. Runtime signals include successful eLNA context setup when `elna_enable` is active and clean `CONTROL_PROC_CONTEXT_RSP` parsing for get/set operations.
