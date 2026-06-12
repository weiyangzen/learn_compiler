# Research: sources/linux/drivers/hv/mshv_common.c

## Purpose
This file implements common MSHV hypercall helpers shared by multiple modules and x86 power-off support for Hyper-V. It abstracts batched VP register access, partition property reads, and, on x86, sleep-state initialization plus S5 power-off hypercalls.

## Important APIs/Data Structures
- `hv_call_get_vp_registers()` and `hv_call_set_vp_registers()` are exported GPL symbols that batch register names/associations to fit within one Hyper-V page.
- `hv_call_get_partition_property()` is an exported scalar property getter.
- `HV_GET_REGISTER_BATCH_SIZE` and `HV_SET_REGISTER_BATCH_SIZE` compute safe rep counts from `HV_HYP_PAGE_SIZE`.
- Under `CONFIG_X86`, `hv_sleep_notifiers_register()` registers `hv_reboot_notifier`, and `hv_machine_power_off()` enters Hyper-V S5 sleep state.

## Control Flow
Register get/set helpers disable local IRQs, take the current CPU's Hyper-V input/output pages, fill fixed fields (`partition_id`, `vp_index`, `input_vtl`), then loop until all requested registers are completed by rep hypercalls. The get path copies output values back into the caller's register array; the set path copies caller associations into the input page.

`hv_call_get_partition_property()` performs one direct hypercall and returns the property value on success. The x86 reboot notifier initializes ACPI S5 sleep-state data during halt or power-off notification so that later `hv_machine_power_off()` can issue `HVCALL_ENTER_SLEEP_STATE`.

## Dependencies
The implementation depends on `asm/mshyperv.h` for per-CPU hypercall buffers and hypercall functions, `hyperv/hvhdk.h` types through `mshv.h`, Linux export support, ACPI sleep-state helpers, reboot notifiers, and local IRQ control.

## Integration Points
`mshv_root_main.c` uses VP register helpers for suspend/resume, dispatch suspend, signal counts, and VP state sizing. `mshv_synic.c` uses the register getter for ARM64 SINT discovery. `mshv_root_main.c` uses the property getter for XSAVE properties in VP state ioctls. External modules can link these exported helpers when the common object is built.

## Risks
The helpers rely on per-CPU hypercall pages while IRQs are disabled; sleeping or preemption-sensitive usage inside these sections would be unsafe. Rep-hypercall progress must be reflected through `hv_repcomp(status)` or loops can stall. The x86 power-off path assumes ACPI S5 data is available and that sleep state initialization has run before entering S5.

## Test/Build Signals
Successful builds require the HVDK structures and hypercall symbols to match the helper layout assumptions. Runtime validation signals include successful VP creation/run flows that read and write suspend registers, successful XSAVE property queries, and x86 halt/power-off paths that do not fail ACPI S5 initialization.
