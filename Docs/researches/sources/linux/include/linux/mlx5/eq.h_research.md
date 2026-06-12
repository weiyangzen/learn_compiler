# Research: sources/linux/include/linux/mlx5/eq.h

## Purpose
This header defines the small public interface for generic mlx5 event queues. It provides EQ sizing constants, creation/destruction APIs, enable/disable notifier attachment, consumer-index handling, and a typed notifier wrapper used by mlx5 firmware event dispatch.

## Important APIs/Data Structures
`MLX5_NUM_CMD_EQE`, `MLX5_NUM_ASYNC_EQE`, and `MLX5_NUM_SPARE_EQE` define standard queue entry counts for command, asynchronous, and spare EQ entries. `struct mlx5_eq_param` carries the requested entry count, a four-word event mask, and the IRQ object used for a queue.

The API surface is `mlx5_eq_create_generic()`, `mlx5_eq_destroy_generic()`, `mlx5_eq_enable()`, `mlx5_eq_disable()`, `mlx5_eq_get_eqe()`, and `mlx5_eq_update_ci()`. `struct mlx5_nb` wraps a kernel `struct notifier_block` with an mlx5 event type byte. `MLX5_NB_INIT()` initializes that wrapper, and `mlx5_nb_cof()` recovers an enclosing object from the notifier pointer.

## Control Flow
Callers create an EQ with device and parameter data, enable it with a notifier block, process EQEs by repeatedly fetching entries through `mlx5_eq_get_eqe()`, and update the queue consumer index. `mlx5_eq_update_cc()` must run on every EQE interrupt-handler path; it writes the consumer index back once the local count reaches `MLX5_NUM_SPARE_EQE`, then resets the local counter so firmware does not consider the queue overflowed. Disable and destroy paths detach the notifier and tear down the queue.

## Dependencies
This header forward-declares `struct mlx5_eq`, `struct mlx5_irq`, and `struct mlx5_core_dev`, and uses `struct notifier_block`, `struct mlx5_eqe`, integer types, `bool`, `unlikely()`, and `container_of()` from included kernel and mlx5 contexts. The event type macro used by `MLX5_NB_INIT()` is expected to come from mlx5 firmware event definitions included by users.

## Integration Points
`driver.h` embeds `struct mlx5_nb` in core command and page-notifier state and exposes EQ notifier registration APIs. The EQ table and IRQ table in `struct mlx5_priv` are the natural owners of these queues. Consumers attach notifier callbacks so firmware EQ events can fan out to command completion, page request, eswitch, clock, and other mlx5 event handlers.

## Risks
The most important risk is consumer-index starvation: failing to call `mlx5_eq_update_cc()` for every EQE can make firmware report queue overflow even if software is processing events. Event masks and notifier event types must match the intended firmware events or callbacks will be missed. The `mlx5_nb_cof()` macro relies on exact embedding layout and will mis-cast if used with the wrong member.

## Test/Build Signals
Build signals include successful compilation of EQ users with notifier initialization and no missing event type macros. Runtime signals include command and asynchronous events being delivered, no firmware EQ overflow reports under interrupt load, balanced EQ create/destroy lifetimes, and notifier callbacks stopping after `mlx5_eq_disable()`.
