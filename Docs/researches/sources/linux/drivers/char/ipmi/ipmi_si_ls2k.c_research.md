# Research: sources/linux/drivers/char/ipmi/ipmi_si_ls2k.c

## Purpose
This file provides Loongson-2K-specific register-access glue for a BMC IPMI KCS interface. It adapts the LS2K hardware register layout to the generic SI engine by supplying custom MMIO byte read/write functions and a minimal platform driver.

## Important APIs and Data Structures
- LS2K register and bit definitions such as `LS2K_KCS_REG_STS`, `LS2K_KCS_REG_DATA_OUT`, `LS2K_KCS_WR_REQ`, and status bits `LS2K_KCS_STS_OBF/IBF/SMS_ATN/CMD`.
- Two MMIO access pairs:
  - `ls2k_mem_inb_v0()` / `ls2k_mem_outb_v0()`
  - `ls2k_mem_inb_v1()` / `ls2k_mem_outb_v1()`
- `ipmi_ls2k_mem_setup()`: maps the MMIO region, reads `LS2K_KCS_VERSION`, chooses the correct access pair, and installs cleanup.
- `ipmi_ls2k_probe()`: populates `struct si_sm_io` for a KCS device and hands it to `ipmi_si_add_smi()`.
- `ipmi_si_ls2k_init()` / `ipmi_si_ls2k_shutdown()`: register/unregister the platform driver.

## Control Flow
- The platform driver matches devices named `"ls2k-ipmi-si"`.
- On probe, a zeroed `si_sm_io` is filled with KCS match info, custom `io_setup`, resource base/size, and owning device.
- `ipmi_si_add_smi()` later invokes `ipmi_ls2k_mem_setup()`, which `ioremap`s the register block and switches between hardware version 0 and version 1 accessor implementations.
- Version 0 accessors treat odd/even offsets as status/data selectors and explicitly clear/set OBF/IBF semantics around data movement.
- Version 1 accessors derive OBF/IBF state from FIFO head/tail toggles, expose synthetic status bits, and acknowledge outbound FIFO consumption by mirroring the FIFO head to tail.
- Remove calls `ipmi_si_remove_by_dev()` so the generic SI core performs full transport teardown.

## Dependencies
- Generic SI declarations from `ipmi_si.h`.
- MMIO helpers and platform resources from standard Linux headers.
- A platform device source elsewhere in the tree must create the `"ls2k-ipmi-si"` device and resource.

## Integration Points
- Acts as one discovery/transport backend plugged into `ipmi_si_intf.c` through `ipmi_si_ls2k_init()` and the standard `ipmi_si_add_smi()` path.
- Supplies only hardware-specific register semantics; all higher-level IPMI request, timeout, and event logic remains in the generic SI core.

## Risks
- The driver maps the resource size into `io.regspacing`, which is repurposed by its custom setup as the `ioremap()` length; this is correct for this backend but semantically different from normal SI spacing fields.
- The versioned accessors encode device-specific FIFO semantics. Any silicon revision mismatch would corrupt KCS status/data interpretation.
- Writes silently return when IBF/FIFO state indicates busy hardware, relying on the generic SI polling/timing logic to retry later.

## Test/Build Signals
- Build signals: guarded behind `CONFIG_IPMI_LS2K` via declarations in `ipmi_si.h`; runtime registration is explicit in `ipmi_si_ls2k_init()`.
- Runtime indicators include `dev_dbg` probe output for address/spacing and successful downstream `ipmi_si_add_smi()` initialization.
- Useful tests would exercise both hardware versions, read/write status transitions, probe/remove flow, and interoperability with the generic KCS state machine.
