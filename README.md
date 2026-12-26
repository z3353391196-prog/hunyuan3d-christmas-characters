# 🧸 Hunyuan3D Christmas Characters (11 GLB Models)

> **模型生成说明 / Generation Attribution**：  
> 本仓库收录的 **全部 11 个 3D 圣诞盲盒风人物模型（`.glb`）均由「腾讯混元 3D（Tencent Hunyuan3D）」大模型生成**，并经过 Draco 几何压缩与 WebP 纹理优化（总计仅 **2.24 MB**），可直接用于 Three.js / React Three Fiber / WebGL 实时渲染。  
>  
> 配套 3D 圣诞小镇主项目：[christmas-wonderland-3d](https://github.com/z3353391196-prog/christmas-wonderland-3d)

---

## 📦 模型清单 / Model Catalog (11 Models)

| # | 文件名 | 角色名称 | 系列 | 体积 | 生成模型 |
| :---: | --- | --- | --- | ---: | --- |
| 01 | `lulu.glb` | 噜噜 (Lulu) | 噜噜 & 噜妹 | 301.0 KB | 腾讯混元 3D（Hunyuan3D） |
| 02 | `lumei.glb` | 噜妹 (Lumei) | 噜噜 & 噜妹 | 237.3 KB | 腾讯混元 3D（Hunyuan3D） |
| 03 | `chiikawa.glb` | 吉伊卡哇 (Chiikawa) | Chiikawa 三小只 | 174.0 KB | 腾讯混元 3D（Hunyuan3D） |
| 04 | `hachiware.glb` | 小八猫 (Hachiware) | Chiikawa 三小只 | 215.7 KB | 腾讯混元 3D（Hunyuan3D） |
| 05 | `usagi.glb` | 乌萨奇 (Usagi) | Chiikawa 三小只 | 181.7 KB | 腾讯混元 3D（Hunyuan3D） |
| 06 | `rilakkuma.glb` | 轻松熊 (Rilakkuma) | 轻松熊 & 熊妹 | 173.1 KB | 腾讯混元 3D（Hunyuan3D） |
| 07 | `korilakkuma.glb` | 熊妹 (Korilakkuma) | 轻松熊 & 熊妹 | 167.0 KB | 腾讯混元 3D（Hunyuan3D） |
| 08 | `shirokuma.glb` | 白熊 (Shirokuma) | 角落生物 | 198.7 KB | 腾讯混元 3D（Hunyuan3D） |
| 09 | `penguin.glb` | 企鹅？ (Penguin?) | 角落生物 | 120.6 KB | 腾讯混元 3D（Hunyuan3D） |
| 10 | `tonkatsu.glb` | 炸猪排 (Tonkatsu) | 角落生物 | 370.3 KB | 腾讯混元 3D（Hunyuan3D） |
| 11 | `neko.glb` | 猫咪 (Neko) | 角落生物 | 158.6 KB | 腾讯混元 3D（Hunyuan3D） |

---

## 🛠️ 技术规格与使用方式 / Specs & Usage

- **格式**：glTF 2.0 Binary (`.glb`)，静态网格（无骨骼，适合配合程序化动作或导入 Blender 补挂骨骼）
- **优化**：Draco 网格压缩 + WebP 漫反射贴图（加载时需挂载 `DRACOLoader`）
- **坐标建议**：在 Three.js 中可基于 `Box3().setFromObject(gltf.scene)` 自动按底面 `y = 0` 落地并归一化身高。

```ts
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/examples/jsm/loaders/DRACOLoader.js';

const draco = new DRACOLoader();
draco.setDecoderPath('/draco/');

const loader = new GLTFLoader();
loader.setDRACOLoader(draco);

loader.load('./models/lulu.glb', (gltf) => {
  scene.add(gltf.scene);
});
```

---

## ⚠️ 声明 / Disclaimer

- 本仓库模型均由 **腾讯混元 3D（Tencent Hunyuan3D）** 生成，**仅供个人学习、技术交流与非商用 3D 场景展示**；
- 角色形象灵感源自公开二次元/潮玩 IP，请勿用于任何商业用途。
