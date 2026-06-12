# Research: sources/linux/include/linux/soc/mediatek/mtk-cmdq.h

## Purpose
Defines the MediaTek CMDQ/GCE client API for constructing command packets that write, poll, synchronize, compute, jump, and signal completion through mailbox-backed hardware.

## Important APIs/Data Structures
Address helpers split physical addresses for CMDQ instructions. `enum cmdq_logic_op` defines arithmetic/logic operations. `struct cmdq_operand` represents register or immediate operands. `struct cmdq_client_reg` describes client register ranges and write callbacks. `struct cmdq_client` wraps mailbox client/channel state. Public functions create/destroy clients and packets and append write, masked-write, read, memory move, event, poll, logic, assign, jump, and EOC commands.

## Control Flow
A driver creates a CMDQ mailbox client, creates a packet, appends commands in hardware order, usually appends EOC, submits the packet through mailbox code, then destroys packet/client resources. Disabled builds return negative errno stubs.

## Dependencies
Depends on mailbox clients, MediaTek CMDQ mailbox ABI, timers, DMA addresses, and `CONFIG_MTK_CMDQ`.

## Integration Points
Display, multimedia, and memory clients batch register programming and synchronize hardware events through CMDQ packets. `struct cmdq_client_reg` bridges device-tree register descriptions to packet callbacks.

## Risks
Command order is critical. Missing EOC, wrong event IDs, or incorrect poll masks can deadlock GCE threads. Physical address helpers must be used correctly for high/low address instructions.

## Test/Build Signals
Build signals include enabled and disabled CMDQ configurations. Runtime signals include packet allocation, mailbox submission, register writes taking effect, event waits releasing, and EOC interrupts arriving.
