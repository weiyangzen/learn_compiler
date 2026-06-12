# Research: sources/linux/drivers/tee/optee/optee_msg.h

## Purpose
`optee_msg.h` defines the OP-TEE message protocol shared between normal world and secure world. It describes parameter encodings, message argument layout, login values, protocol identity/revision constants, protected-memory use cases, and OP-TEE command IDs.

## Important APIs/Data Structures
Key structures are `struct optee_msg_param_tmem`, `struct optee_msg_param_rmem`, `struct optee_msg_param_fmem`, `struct optee_msg_param_value`, `struct optee_msg_param`, and `struct optee_msg_arg`. Important macros include parameter type/flag/cache definitions, `OPTEE_MSG_GET_ARG_SIZE()`, API UID/revision constants, OS revision function IDs, protected-memory use-case IDs, and command IDs such as `OPTEE_MSG_CMD_OPEN_SESSION`, `INVOKE_COMMAND`, `REGISTER_SHM`, `DO_BOTTOM_HALF`, and `GET_PROTMEM_CONFIG`.

## Control Flow
The header has no runtime flow. Runtime code fills `struct optee_msg_arg`, attaches typed parameters, and passes it through SMC or FF-A transports. Secure world consumes the command and updates return fields and output parameters in place.

## Dependencies
It depends only on Linux bitops and integer types, but semantically depends on the OP-TEE secure-world ABI.

## Integration Points
All OP-TEE implementation files include or depend on these layouts through `optee_private.h`. `call.c`, `smc_abi.c`, `ffa_abi.c`, `rpc.c`, and `protmem.c` construct or parse these structures.

## Risks
This is an ABI header; field order, sizes, and numeric values must remain compatible with secure world. TMEM, RMEM, and FMEM encodings differ by transport, so using the wrong parameter variant can corrupt offsets or memory handles. Non-contiguous page-list and protected-memory command descriptions encode subtle alignment and ownership requirements.

## Test/Build Signals
Signals include successful open/invoke/close commands across both ABIs, correct argument size calculations for variable parameter counts, shared-memory registration/unregistration, and protected-memory configuration commands returning expected values.
