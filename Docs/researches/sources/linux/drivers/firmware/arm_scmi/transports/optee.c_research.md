# Research: sources/linux/drivers/firmware/arm_scmi/transports/optee.c

## Purpose
`optee.c` implements the SCMI transport over the OP-TEE SCMI PTA service. It can use static SCMI SMT shared memory or dynamically allocated OP-TEE shared memory carrying SCMI MSG buffers.

## Important APIs/Data Structures
`enum scmi_optee_pta_cmd` defines PTA commands for capabilities, process SMT channel, process SMT channel message, get channel, and process MSG channel.

Capability bits distinguish SMT header and MSG header support.

`struct scmi_optee_channel` stores OP-TEE channel ID/session, capability mode, response length, mutex, SCMI channel info, SMT or MSG request buffer, IO ops, optional TEE shm, and list linkage.

`struct scmi_optee_agent` stores the OP-TEE device, TEE context, service capabilities, mutex, and channel list.

`scmi_optee_ops` implements SCMI transport operations for availability, setup/free, send, mark-txdone, fetch-response, and clear-channel.

## Control Flow
The TEE client driver probes the OP-TEE SCMI PTA, opens a TEE context, fetches capabilities, publishes the singleton agent, and registers the platform SCMI transport driver.

Channel setup reads `linaro,optee-channel-id`, chooses static shmem if a `shmem` property exists or dynamic TEE shm otherwise, opens a session, optionally marks it as a system session, asks OP-TEE for the final channel handle, enables polling/no-completion-IRQ behavior, and adds the channel to the agent list.

Sending locks the channel, prepares either MSG or SMT buffer, invokes the matching PTA process command, and leaves the lock held until `mark_txdone()`. Response fetching uses either SCMI MSG helpers or shmem helpers.

## Dependencies
The file depends on the Linux TEE client API, OP-TEE implementation matching, OF properties, platform driver registration, SCMI shared-memory and message core helpers, mutex/list primitives, and UUID matching.

## Integration Points
It binds the TEE client UUID for the SCMI PTA and separately registers an SCMI platform driver for `compatible = "linaro,scmi-optee"`. The SCMI core interacts through `scmi_optee_desc`.

## Risks
Only one OP-TEE SCMI service is supported globally. Removal avoids closing the TEE context if channels remain, so lifecycle ordering matters. Dynamic MSG mode and static SMT mode have different buffer semantics. All invocations map PTA failures to generic transport errors such as `-EIO` or `-EOPNOTSUPP`.

## Test/Build Signals
Build with `CONFIG_ARM_SCMI_TRANSPORT_OPTEE`. Runtime validation includes TEE context open, PTA capability success, platform driver registration, channel acquisition, successful SMT/MSG command invocation, correct `rx_len` handling in MSG mode, and clean removal after all channels are freed.
