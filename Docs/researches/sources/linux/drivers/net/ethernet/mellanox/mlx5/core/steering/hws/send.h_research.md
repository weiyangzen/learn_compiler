# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.h

## Purpose
`send.h` defines the HWS send-engine ABI shared by rule, matcher, and send implementation code. It describes GTA WQE layout, SQ/CQ ring state, dependent WQE staging, completion buffering, and the public functions used to open queues and post STE updates.

## Important APIs and Data Structures
- WQE constants and enums include `MAX_WQES_PER_RULE`, `mlx5hws_wqe_opcode`, `mlx5hws_wqe_opmod`, `mlx5hws_wqe_gta_opcode`, `mlx5hws_wqe_gta_opmod`, and `mlx5hws_wqe_gta_sz`.
- WQE wire layouts include `mlx5hws_wqe_ctrl_seg`, `mlx5hws_wqe_gta_ctrl_seg`, `mlx5hws_wqe_gta_data_seg_ste`, `mlx5hws_wqe_gta_data_seg_arg`, and `mlx5hws_wqe_gta`.
- Runtime state is modeled by `mlx5hws_send_ring_cq`, `mlx5hws_send_ring_sq`, `mlx5hws_send_ring`, `mlx5hws_send_ring_priv`, `mlx5hws_send_ring_dep_wqe`, and `mlx5hws_send_engine`.
- Posting contracts use `mlx5hws_send_engine_post_ctrl`, `mlx5hws_send_engine_post_attr`, and `mlx5hws_send_ste_attr`.
- Inline helpers expose empty/full/error checks, used-entry accounting, and generated software completions.

## Control Flow
Callers open queues through `mlx5hws_send_queues_open()`, start one WQE post with `mlx5hws_send_engine_post_start()`, reserve WQEBB buffers with `mlx5hws_send_engine_post_req_wqe()`, finish with `mlx5hws_send_engine_post_end()`, and then poll completions. Higher-level callers normally fill `mlx5hws_send_ste_attr` and invoke `mlx5hws_send_ste()` or `mlx5hws_send_stes_fw()` rather than manipulating WQEBBs directly.

## Dependencies
- Depends on mlx5 core types such as `mlx5_core_dev`, `mlx5_cqwq`, `mlx5_wq_ctrl`, `mlx5_core_cq`, `mlx5_wq_cyc`, and `mlx5_uars_page`.
- Depends on HWS rule, context, match tag, and flow operation status/result types from surrounding headers.
- Uses Linux synchronization primitives including `struct mutex`.

## Integration Points
- `send.c` is the sole implementation of the declarations in this header.
- Rule code uses `mlx5hws_send_ste_attr` to map rule STE data onto RTC IDs and retry RTC IDs.
- Queue users rely on `mlx5hws_send_engine_full()` and `mlx5hws_send_engine_empty()` for flow-control/drain decisions.
- Firmware and direct-post paths both converge on completion entries described here.

## Risks
- The WQE structs represent hardware layouts; field size, endianness, and padding changes can break firmware ABI.
- `mlx5hws_send_engine_gen_comp()` has no overflow check and assumes callers respect `num_entries` accounting.
- `used_entries` inline accounting is not atomic; callers must provide the intended queue serialization.
- `MAX_WQES_PER_RULE` encodes an assumption about WQEBBs per operation and maximum operations per rule.

## Test and Build Signals
- Build should catch struct type visibility and prototype drift against `send.c`.
- Runtime tests should exercise direct and firmware send paths that populate both STE and modify-argument WQE layouts.
- Static analysis should check ring index masking, completion ring wraparound, and unguarded inline accounting.
