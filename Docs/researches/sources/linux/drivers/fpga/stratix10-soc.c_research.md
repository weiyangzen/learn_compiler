# Research: sources/linux/drivers/fpga/stratix10-soc.c

## Purpose
This platform FPGA manager programs Intel Stratix 10 and Agilex SoC FPGAs through the privileged Stratix10 service layer. It delegates reconfiguration commands and data buffers to firmware/EL3 services because direct FPGA programming requires higher privilege.

## Important APIs/Data Structures
`struct s10_priv` stores the service channel/client, completion, four service buffers, and bitset status. `struct s10_svc_buf` tracks a service-allocated buffer and lock bit. `s10_ops` implements manager `write_init`, `write`, and `write_complete`; there is no custom state op.

## Control Flow
Module init locates the firmware `svc` node, populates matching child devices, and registers the platform driver. Probe requests the `fpga` service channel and registers the manager. `write_init` sends `COMMAND_RECONFIG`, waits for OK, and allocates four 512 KiB service buffers. `write` cycles buffers through `COMMAND_RECONFIG_DATA_SUBMIT`, waits for buffer-return/submitted callbacks, and frees buffers after all data is sent. `write_complete` repeatedly sends `COMMAND_RECONFIG_STATUS` until completed or error/timeout.

## Dependencies
The file depends on the Intel Stratix10 service client API, OF platform population, completions, FPGA manager core, and service-layer timeout constants. Buffer ownership is shared asynchronously with service callbacks.

## Integration Points
It binds `intel,stratix10-soc-fpga-mgr` and `intel,agilex-soc-fpga-mgr`, registers `Stratix10 SOC FPGA Manager`, and uses service command codes for reconfiguration. Region programming can request full or partial reconfiguration; partial sets `COMMAND_RECONFIG_FLAG_PARTIAL`.

## Risks
Asynchronous buffer return is complex: leaked locks or missed callbacks can stall writes. `s10_send_buf()` returns `-ENOBUFS` when all buffers are busy, and the write loop relies on subsequent callbacks to make progress. Timeouts depend on service-layer constants and firmware behavior. All service buffers must be freed even on failure.

## Test/Build Signals
Build signals include Stratix10 service firmware APIs and OF support. Runtime signals include service channel acquisition, OK after `COMMAND_RECONFIG`, buffer-submitted/buffer-done callbacks, all buffers freed after write, and completed status during `write_complete`.
