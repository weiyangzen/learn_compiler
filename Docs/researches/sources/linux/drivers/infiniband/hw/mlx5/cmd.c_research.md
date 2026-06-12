# Research: sources/linux/drivers/infiniband/hw/mlx5/cmd.c

## Purpose
`cmd.c` provides mlx5 RDMA-provider command wrappers around mlx5 core firmware command execution. It centralizes input/output buffer setup for special mkeys, congestion parameters, transport domains, PDs, multicast groups, XRCDs, MAD IFC, UARs, TIR/TIS/RQT destruction, and VUID queries.

## Important APIs/Data Structures
- `mlx5r_cmd_query_special_mkeys()` populates special mkeys in `dev->mkeys` when hardware advertises terminate, dump-fill, or null mkey support.
- `mlx5_cmd_query_cong_params()` is used by congestion debugfs to read RoCE congestion control nodes.
- Resource wrappers include `mlx5_cmd_alloc_transport_domain()`, `mlx5_cmd_dealloc_transport_domain()`, `mlx5_cmd_dealloc_pd()`, `mlx5_cmd_xrcd_alloc()`, `mlx5_cmd_xrcd_dealloc()`, `mlx5_cmd_uar_alloc()`, and `mlx5_cmd_uar_dealloc()`.
- Multicast wrappers are `mlx5_cmd_attach_mcg()` and `mlx5_cmd_detach_mcg()`.
- `mlx5_cmd_mad_ifc()` sends MAD packets through firmware, with SMI-specific port translation.
- `mlx5_cmd_query_vuid()` queries a virtual unique identifier using the device VHCA ID and data-direct selector.

## Control Flow
Each wrapper creates a zeroed command input buffer, sets the firmware opcode and relevant fields with `MLX5_SET()`, calls an mlx5 command executor, and extracts returned fields with `MLX5_GET()` when needed. Destroy/dealloc helpers generally ignore or return the direct command status depending on their signature. MAD IFC allocates variable-size input/output buffers, copies the incoming MAD into the command, maps SMI device ports to native ports when required, executes the command, copies the response MAD out, and frees the buffers.

## Dependencies
The file depends on `cmd.h`, `mlx5_ib.h`, mlx5 command layout macros, mlx5 core command executors, RDMA GID/MAD structures, SMI port translation helpers, and device capability macros.

## Integration Points
Sibling mlx5 RDMA files call these wrappers instead of open-coding firmware command buffers. `cong.c` uses `mlx5_cmd_query_cong_params()`. Resource management code in QP, MR, UAR, multicast, and XRC paths uses allocation/deallocation wrappers. MAD handling paths use `mlx5_cmd_mad_ifc()`. Device initialization uses special mkey discovery.

## Risks
Command buffer field names and opcodes must match firmware layout definitions exactly. Some destroy helpers return `void` and ignore firmware failures, which is acceptable only when callers cannot recover or are in cleanup paths. `mlx5r_cmd_query_special_mkeys()` mixes host and big-endian stored mkey representations; consumers must expect the stored format. MAD IFC allocation failure and SMI port remapping are critical for management traffic. VUID output assumes the caller supplied storage for `array1024_auto` bytes.

## Test/Build Signals
Build signals include command layout macro availability and prototypes matching `cmd.h`. Runtime signals include successful special mkey discovery during probe, congestion query success, allocation/deallocation of TD/XRCD/UAR resources, multicast attach/detach on UD QPs, MAD IFC responses on normal and SMI devices, and correct cleanup behavior when firmware commands fail.
