# Research: sources/linux/drivers/platform/x86/dell/dell-smbios-smm.c

## Purpose
`dell-smbios-smm.c` provides the SMI/SMM backend for the Dell SMBIOS calling interface. It uses `dcdbas` to allocate a firmware-visible buffer and trigger the SMI described by the DMI calling-interface table.

## Important APIs/Data Structures
The backend stores DMI-derived `da_command_address` and `da_command_code`, a `struct smi_buffer`, and a `struct calling_interface_buffer *buffer` mapped onto the SMI buffer. `dell_smbios_smm_call()` is the backend call function registered with the base. `test_wsmt_enabled()` checks whether WSMT blocks SMM operation by reading the WSMT token through SMM.

## Control Flow
Initialization allocates a page-sized SMI buffer with `dcdbas_smi_alloc()`, walks DMI type `0xda` to find command address/code, tests WSMT, creates a platform device, and registers with the SMBIOS base at priority 0. A call copies input into the shared buffer under `smm_mutex`, fills `struct smi_cmd` with DMA address in `ebx`, triggers `dcdbas_smi_request()`, then copies firmware output back.

## Dependencies
This file depends on `dcdbas.h` exported helpers, DMI, platform devices, mutexes, and the SMBIOS base API. Kconfig requires `DCDBAS` and `DELL_SMBIOS`.

## Integration Points
It is linked into the `dell-smbios` aggregate module when `CONFIG_DELL_SMBIOS_SMM` is enabled. The base module calls `init_dell_smbios_smm()` and may choose this backend when WMI is absent or lower priority.

## Risks
SMI calls require correct 32-bit firmware-visible DMA addresses. If WSMT is enabled, SMM is disabled to avoid unsafe or nonfunctional calls. The code assumes the DMI table provides valid command address/code. Shared buffer access is serialized, but firmware execution remains opaque.

## Test/Build Signals
Build requires `CONFIG_DCDBAS`. Runtime tests should verify backend registration only when SMM works, correct fallback when WSMT disables SMM, successful SMBIOS token read through SMM, and cleanup freeing the SMI buffer and unregistering the platform device.
