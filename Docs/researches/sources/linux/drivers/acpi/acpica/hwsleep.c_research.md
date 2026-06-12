# Research: sources/linux/drivers/acpi/acpica/hwsleep.c

**Purpose**
This file implements legacy ACPI sleep and wake handling through FADT PM1 registers for non-reduced-hardware systems. It covers entering sleep, preparing wake state, and post-resume cleanup.

**Important APIs/Data Structures**
- `acpi_hw_legacy_sleep(u8 sleep_state)`: programs PM1 control registers and waits for wake status.
- `acpi_hw_legacy_wake_prep(u8 sleep_state)`: restores S0 sleep type values before OS-specific resume work.
- `acpi_hw_legacy_wake(u8 sleep_state)`: re-enables runtime GPEs, runs wake methods, and restores fixed events.
- `struct acpi_bit_register_info`: describes sleep type / enable bit positions and masks.
- Globals such as `acpi_gbl_sleep_type_a`, `acpi_gbl_sleep_type_b`, `acpi_gbl_system_awake_and_running`, and `acpi_gbl_fixed_event_info`.

**Control Flow**
`acpi_hw_legacy_sleep` clears wake status, disables GPEs, enables wakeup GPEs, reads PM1 control, injects `SLP_TYP`, writes PM1 once, sets `SLP_EN`, optionally flushes caches, delegates to `acpi_os_enter_sleep`, writes PM1 again, retries S4/S5 enable if execution continues, then polls `WAKE_STATUS`. Wake-side flow is split: `acpi_hw_legacy_wake_prep` forces S0 sleep type if available, while `acpi_hw_legacy_wake` clears cached sleep type state, sets `_SST`, restores GPE routing, executes `_WAK`, clears wake status, and re-enables power/sleep buttons.

**Dependencies**
Relies on bit-register helpers, PM1 register read/write helpers, GPE management, fixed-event metadata, ACPI sleep-method helpers, and OSL hooks such as `acpi_os_enter_sleep`, `acpi_os_stall`, and cache flush support.

**Integration Points**
This file is the legacy backend selected by the public sleep interfaces in `hwxfsleep.c`. It also coordinates with namespace-evaluated firmware methods indirectly through `_SST`/`_WAK` helper calls and uses global sleep type values prepared elsewhere.

**Risks**
Behavior depends on strict interrupt-state preconditions, firmware-provided sleep type values, and fragile platform timing. The S4/S5 retry path and polling loops exist specifically for buggy hardware, so regressions here can produce hangs, failed suspend, or broken resume event routing.

**Test/Build Signals**
Compiled only when `!ACPI_REDUCED_HARDWARE`. The file emits detailed debug traces and treats many helper failures as immediate aborts, which is a strong signal that integration testing should exercise S1-S5 transitions, wake status polling, and fixed-event re-enable paths on real hardware.
