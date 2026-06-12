# Research: sources/linux/drivers/tee/optee/optee_rpc_cmd.h

## Purpose
`optee_rpc_cmd.h` defines kernel-handled OP-TEE RPC command IDs and parameter contracts. It documents requests that secure world can send back to normal world during a TEE call.

## Important APIs/Data Structures
The command IDs include `OPTEE_RPC_CMD_GET_TIME`, `OPTEE_RPC_CMD_NOTIFICATION`, `OPTEE_RPC_CMD_SUSPEND`, `OPTEE_RPC_CMD_SHM_ALLOC`, `OPTEE_RPC_CMD_SHM_FREE`, `OPTEE_RPC_CMD_I2C_TRANSFER`, and RPMB commands `PROBE_RESET`, `PROBE_NEXT`, and `RPMB_FRAMES`. It also defines SHM types, notification actions, I2C transfer modes/flags, and RPMB device type values.

## Control Flow
There is no runtime flow in the header. `rpc.c`, `smc_abi.c`, and `ffa_abi.c` switch on these IDs when secure world returns an RPC command and then fill the same `struct optee_msg_arg` with return values.

## Dependencies
It depends on bit definitions and on the OP-TEE message protocol that carries these command IDs.

## Integration Points
`rpc.c` is the primary consumer. The SMC and FF-A ABI files intercept SHM alloc/free commands because those transports encode memory references differently, then delegate other commands to `optee_rpc_cmd()`.

## Risks
The parameter layout comments are part of the ABI contract. If a command handler accepts the wrong parameter count or type, secure-world RPC can fail or expose kernel memory incorrectly. RPMB routing values also decide whether requests stay in-kernel or go to tee-supplicant.

## Test/Build Signals
Runtime signals include successful time, notification, suspend, SHM allocation/free, optional I2C transfer, and RPMB probe/frame RPC handling. Build signals are availability of command constants to all transport implementations.
