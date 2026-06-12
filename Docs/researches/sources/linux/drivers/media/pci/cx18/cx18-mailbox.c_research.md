# Research: sources/linux/drivers/media/pci/cx18/cx18-mailbox.c

## Purpose
This file implements mailbox communication between the host EPU side and CX23418 firmware processors, plus deferred processing of incoming firmware commands such as DMA completion and debug messages.

## Important APIs/Data Structures
Public functions are `cx18_api()`, `cx18_vapi_result()`, `cx18_vapi()`, `cx18_api_func()`, `cx18_api_epu_cmd_irq()`, and `cx18_in_work_handler()`. `struct cx18_api_info` maps firmware commands to target RPU and timeout flags. Work-order handling uses `struct cx18_in_work_order`, `struct cx18_mailbox`, and `struct cx18_mdl_ack`.

## Control Flow
Outgoing API calls find command metadata, serialize on the target mailbox mutex, wait for any prior request to be acked, write command/args/error/request/ack fields into SCB mailboxes, signal firmware with SW1, wait for SW2 ack wakeup, collect returned args and error, and optionally sleep for slow commands. Incoming IRQ handling copies CPU/APU mailbox fields into a free work order, detects stale self-acked mailboxes, performs fast command-specific IRQ processing and acking, then queues deferred work if needed. Deferred work dispatches DMA done notifications to DVB, vb2 YUV, ALSA PCM, or file queues, reloads firmware MDLs, and wakes wait queues.

## Dependencies
It depends on bitops, central driver state, IO helpers, SCB layout, IRQ constants, queue/stream helpers, DVB demux, vb2, and ALSA callback integration.

## Integration Points
Firmware init and stream control use `cx18_vapi*`. The cx2341x control handler calls `cx18_api_func()`. IRQ handling enters through `cx18_api_epu_cmd_irq()`. Fileops reads from queues filled by DMA completion here.

## Risks
Mailbox request/ack sequencing is timing-sensitive. Stale mailboxes are tolerated with integrity checks, but lost MDLs can still occur. Work-order pool exhaustion drops incoming processing. DMA routing depends on stream type and active callbacks.

## Test/Build Signals
Build validates command constants and SCB/mailbox layouts. Runtime signs include successful firmware API commands, DMA completion filling queues, DVB TS delivery, YUV vb2 buffers completing, ALSA PCM callbacks, and absence of frequent stale-mailbox warnings.
