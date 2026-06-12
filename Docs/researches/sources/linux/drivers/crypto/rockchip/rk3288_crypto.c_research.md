# Research: sources/linux/drivers/crypto/rockchip/rk3288_crypto.c

## Purpose
Implements the Rockchip crypto platform-driver core: instance discovery, clock/reset/runtime-PM handling, shared IRQ completion, debugfs statistics, and registration of skcipher/ahash engine algorithms.

## Important APIs/Data Structures
- Global instance manager `rocklist` and selector `get_rk_crypto()`.
- Variant descriptions for RK3288, RK3328, and RK3399 clock expectations.
- Resource/PM helpers:
  - `rk_crypto_get_clks()`
  - `rk_crypto_enable_clk()`
  - `rk_crypto_disable_clk()`
  - `rk_crypto_pm_init()` / `rk_crypto_pm_exit()`
  - runtime PM callbacks `rk_crypto_pm_suspend()` / `rk_crypto_pm_resume()`
- Interrupt and registration:
  - `rk_crypto_irq_handle()`
  - `rk_crypto_register()`
  - `rk_crypto_unregister()`
- Probe/remove:
  - `rk_crypto_probe()`
  - `rk_crypto_remove()`

## Control Flow
- Probe allocates `rk_crypto_info`, retrieves SoC variant data, toggles reset, maps registers, validates/downclocks clocks if needed, requests the shared IRQ, allocates a crypto engine, and enables runtime PM.
- Each device is inserted into `rocklist`; the first device added is responsible for global algorithm registration and debugfs creation.
- `get_rk_crypto()` returns devices in round-robin order so per-request algorithm code can distribute work across instances.
- IRQ handler acknowledges interrupt status, marks success/failure in `dev->status`, and completes a `completion` object waited on by algorithm code.
- Remove drops the device from the list and unregisters algorithms only when the final instance disappears.

## Dependencies
- Uses platform bus, clock bulk APIs, reset control, runtime PM, debugfs, crypto engine, and the algorithm descriptor objects declared in `rk3288_crypto.h`.
- Depends on the separate skcipher source object for half of the registered algorithms.

## Integration Points
- Matches `rockchip,rk3288-crypto`, `rockchip,rk3328-crypto`, and `rockchip,rk3399-crypto`.
- Registers both skcipher and ahash engine algorithms through `crypto_engine_register_*`.
- Debugfs exposes per-device and per-algorithm request/fallback statistics.

## Risks
- Algorithm registration is global but device instances are per-platform; bugs around first/last instance handling can leave algorithms registered with no backing hardware or unregister too early.
- Error unwinding in `rk_crypto_register()` uses `rk_cipher_algs[i]` inside the rollback loop when it likely meant `rk_cipher_algs[k]`, which is suspicious and potentially wrong for mixed algorithm types.
- Probe ignores the return value of `crypto_engine_start()`, so engine start failure would not be handled explicitly.

## Test/Build Signals
- Probe success depends on reset, clocks, IRQ, engine allocation, and PM all working.
- Runtime signal includes debugfs stats growth, round-robin multi-instance selection, and interrupt-driven completion behavior.
