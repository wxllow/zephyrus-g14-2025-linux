# ROG Zephyrus G14 (2025) on Linux

## Compatibility Table

Legend

- ✅ Works out of the box
- 🔧 Requires action (config)
- ⚠️ Has issues (usable but imperfect)
- ❌ Doesn't work

| Component | Status | Notes |
|---|:---:|---|
| Keyboard | ✅ | Standard keys and layout work out of the box (at least for en_US) |
| Trackpad | ✅ | Multi-touch and tapping work with modern kernels + libinput. |
| Camera | ✅ | Integrated webcam works with V4L2. |
| Microphone | ✅ | Internal mic works (PipeWire). |
| Display | ✅ | Internal display outputs at 2880x1800; configurable for 60Hz or 120Hz |
| VRR (Variable Refresh Rate) | ✅ | VRR works with supported desktop environments on Wayland |
| AMD Radeon Integrated graphics (iGPU) | ✅ | Works with mainline drivers with `mesa`. |
| Keyboard backlight | 🔧 | Requires vendor tooling (see [asusd](...)). |
| NVIDIA drivers | 🔧 | Use `nvidia-open` (recommended for RTX 40xx/50xx); see details. |
| Power management | 🔧 | Using [asusd](...) with `power-profiles-daemon` is recommended |
| Optimus graphics / MUX switch | 🔧 | Works with proper tooling (`supergfxctl`, `switcherooctl`). See [Graphics](...)|
| Speakers | ⚠️ | Works but needs custom config for setting volume; quality is worse than Windows, but EasyEffects convolver helps. See [Audio](...) |
| Lightbar | ❌ | Not supported by `asusd` at this time. |
| HDR | ❌ | HDR option does not appear on Wayland. |

---

_Last updated: November 16, 2025_

