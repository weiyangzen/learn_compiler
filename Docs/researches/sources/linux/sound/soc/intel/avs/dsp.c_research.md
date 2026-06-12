# Research: sources/linux/sound/soc/intel/avs/dsp.c

## Purpose
Implements common AVS DSP core power/reset/stall operations plus module and pipeline lifecycle helpers.

## Important APIs/data structures
Key APIs are `avs_dsp_core_power/reset/stall/enable/disable()`, internal refcount helpers `avs_dsp_get_core()/put_core()`, `avs_dsp_init_module()`, `avs_dsp_delete_module()`, `avs_dsp_create_pipeline()`, and `avs_dsp_delete_pipeline()`.

## Control flow
Core operations update ADSPCS register fields and poll for confirmation. Enabling a core powers it, exits reset, and unstalls it; disabling stalls, resets, then powers down. Non-main cores are refcounted, with D0ix disabled while active. Module init allocates an instance ID, ensures the target core is running, loads module code if this is the first instance, sends init IPC, and unwinds on failure. Module delete frees IDs, unloads loadable modules when last instance disappears, and releases the core. Pipeline helpers allocate/free IDs around create/delete IPCs.

## Dependencies
Depends on HDA ADSP register helpers, AVS IPC APIs, module metadata/ID allocators, firmware module-entry data, IDA allocation, and tracepoints.

## Integration points
Called by path/topology execution code and firmware loader paths. Platform ops tables point common `.power`, `.reset`, and `.stall` callbacks here for many chip families.

## Risks
Core refcount underflow or mismatched module delete paths can power down active cores. Load/unload decisions depend on module ID allocator state and firmware module metadata. Error unwinding must release module IDs and cores in the right order.

## Test/build signals
Build signals are common AVS core linkage. Runtime signals include ADSPCS polling errors, module load/unload IPC errors, pipeline ID allocation failures, and power-state transitions during stream creation/destruction.
