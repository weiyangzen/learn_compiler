# Research: sources/linux/tools/power/acpi/tools/pfrut/pfrut.c

## Purpose

`pfrut.c` is a root-only userspace tool for ACPI Platform Firmware Runtime Update operations and PFRT telemetry retrieval.

## Important APIs and Data Structures

It uses command flags for loading capsules, staging, activation, capability queries, telemetry configuration, and log reading. Important kernel-facing structures include `pfru_update_cap_info`, `pfrt_log_data_info`, and `pfrt_log_info`, pulled from `PFRUT_HEADER`. Ioctls include `PFRU_IOC_QUERY_CAP`, `PFRU_IOC_SET_REV`, `PFRU_IOC_STAGE`, `PFRU_IOC_ACTIVATE`, `PFRU_IOC_STAGE_ACTIVATE`, `PFRT_LOG_IOC_GET_DATA_INFO`, `PFRT_LOG_IOC_GET_INFO`, and `PFRT_LOG_IOC_SET_INFO`.

## Control Flow

Startup requires root, parses long or short options, opens update and telemetry devices, then handles early query or log-info requests. Otherwise it applies telemetry settings, optional update revision, optional capsule loading by mmap/write, optional stage/activate action, and optional telemetry log mmap/read.

## Dependencies

It depends on `/dev/acpi_pfr_update0`, `/dev/acpi_pfr_telemetry0`, libuuid, POSIX file/mmap APIs, and kernel headers defining the PFRU/PFRT ioctl ABI.

## Integration Points

The tool is the userspace frontend for ACPI PFRU and PFRT drivers, bridging capsule files and telemetry logs to kernel device interfaces.

## Risks

Firmware update operations are privileged and potentially destructive. The code applies `PFRT_LOG_IOC_SET_INFO` even when no log setting changed, with sentinel values, so ABI expectations matter. Capsule size and write result handling should be validated carefully.

## Test and Build Signals

Signals include root-only enforcement, capability query output with UUIDs, successful telemetry info reads, safe failure when devices are absent, and controlled stage/activate tests on supported hardware.
