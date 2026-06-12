# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.c

## Purpose

This file owns mlx5 FPGA device lifecycle management. It allocates FPGA state when the core device advertises FPGA capability, validates loaded FPGA images, initializes FPGA connection resources, handles FPGA error events, and tears the FPGA subsystem down during device stop/cleanup.

## Important APIs/Data Structures

- `mlx5_fpga_init()` allocates `struct mlx5_fpga_device` and attaches it to `mdev->fpga` when FPGA capability is present.
- `mlx5_fpga_device_start()` reads FPGA caps/status, validates image load state, reserves GIDs, registers FPGA error notifiers, initializes connection resources, and optionally resets/bypasses the sandbox.
- `mlx5_fpga_device_stop()` reverses start-time setup when the FPGA was successfully started.
- `mlx5_fpga_cleanup()` calls stop, frees the FPGA object, and clears `mdev->fpga`.
- Error string tables and `mlx5_fpga_event()` decode FPGA and FPGA QP error EQEs and trigger device health recovery.
- `state_lock` protects `fdev->state` transitions.

## Control Flow

Initialization is lightweight: if the core device lacks FPGA capability, it returns success without allocating anything. Otherwise it allocates the FPGA object, initializes its lock and state, and stores the mlx5 device pointer.

Start is more involved. It reads FPGA capability registers, queries status/admin/operational image, logs identity, and skips QP setup for lookaside FPGA IDs. For bump-in-the-wire FPGA devices, it checks maximum QP count, reserves GIDs, registers FPGA error notifiers, initializes connection resources through `mlx5_fpga_conn_device_init()`, and for a user image performs sandbox bypass/reset/bypass-off. The final state becomes success or failure under `state_lock`.

Stop returns early if there is no FPGA, if the FPGA is lookaside, or if state was not success. Otherwise it marks state none, optionally puts the sandbox back into bypass, cleans connection resources, unregisters notifiers, and unreserves GIDs. Error EQE handling maps event type to syndrome string; if the device was in success state, it warns and triggers mlx5 health work.

## Dependencies

The file depends on core mlx5 device capability and health APIs, EQ notifier APIs, FPGA command helpers from `fpga/cmd.h`, and connection resource helpers from `fpga/conn.h`. It uses firmware capability macros for FPGA ID, image version, sandbox product metadata, and shell QP count.

## Integration Points

The mlx5 core device lifecycle calls `mlx5_fpga_init()`, `mlx5_fpga_device_start()`, `mlx5_fpga_device_stop()`, and `mlx5_fpga_cleanup()`. The SDK and connection layers depend on `mdev->fpga` having been initialized and successfully started. Error events integrate with the EQ notifier subsystem and health recovery through `mlx5_trigger_health_work()`.

## Risks

Start has multiple partially initialized states; unwind ordering must unregister notifiers, clean connection resources, and unreserve GIDs consistently. Lookaside FPGA IDs intentionally skip QP setup and stop cleanup, so consumers must not assume connection resources always exist. Error handling triggers broad health recovery because FPGA path failures can affect network traffic. `mlx5_fpga_name()` returns a static buffer for unknown IDs, so concurrent unknown-ID logging could race on text content.

## Test/Build Signals

Build signals include `CONFIG_MLX5_FPGA` compilation and successful linkage with FPGA command/connection helpers. Runtime signals include logs for FPGA status, image, card name, version, SBU product identifiers, and successful state transition to success. Error-event tests should produce decoded syndrome logs and trigger health work only when the FPGA is in success state. Stop/cleanup should unregister notifiers and release GIDs without warnings.
