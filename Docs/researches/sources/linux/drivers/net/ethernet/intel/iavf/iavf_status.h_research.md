# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_status.h

## Purpose
`iavf_status.h` defines the driver-internal `enum iavf_status` status code space. These negative status values represent hardware, AdminQ, firmware, configuration, memory, queue, and unsupported-operation failures before conversion to Linux errno values or diagnostic strings.

## Important APIs/Data Structures
The only data structure is `enum iavf_status`. `IAVF_SUCCESS` is `0`; all errors are negative values. Notable groups include NVM and PHY errors, configuration and parameter errors, reset/link/autoneg errors, queue and descriptor errors, AdminQ errors such as `IAVF_ERR_ADMIN_QUEUE_ERROR`, `IAVF_ERR_ADMIN_QUEUE_TIMEOUT`, `IAVF_ERR_ADMIN_QUEUE_FULL`, `IAVF_ERR_ADMIN_QUEUE_NO_WORK`, unsupported/not-implemented errors, firmware API version mismatch, and critical AdminQ errors.

## Control Flow
This header has no executable control flow. Runtime code returns or compares these enum values after hardware/AdminQ operations. In the listed `iavf_virtchnl.c`, `iavf_send_pf_msg()` receives an `enum iavf_status` from `iavf_aq_send_msg_to_pf()`, logs it through `iavf_stat_str()`, and converts it through `iavf_status_to_errno()`.

## Dependencies
There are no includes beyond the header guard. The enum is consumed by functions that translate IAVF-specific status to Linux errno and strings; those translators are declared outside the listed files.

## Integration Points
The status enum is part of the low-level contract between AdminQ helpers, virtchnl messaging, and higher-level driver state machines. It allows code that does not directly return Linux errno to still convey precise failure categories to logging and conversion helpers.

## Risks
Changing numeric values can break assumptions in translators, logs, or code that persists/interprets raw statuses. Because many values are broad legacy categories, callers must not assume every status maps one-to-one to a unique recovery path. New errors should be added carefully to preserve existing ABI-like expectations inside the driver.

## Test/Build Signals
Compile coverage comes from any file including `iavf_type.h` or directly including this header. Runtime signals are correct error logging and errno conversion on AdminQ failures, timeout paths, unsupported feature requests, and firmware/API mismatch handling.
