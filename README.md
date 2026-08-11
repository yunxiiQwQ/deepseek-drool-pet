# DeepSeek Drool Pet

一个非官方、同人制作的 Codex Desktop v2 动态宠物：流口水 DeepSeek 酱。

![动作预览](preview/contact-sheet.png)

## 特性

- Codex v2 宠物图集，尺寸为 `1536 × 2288`
- 9 个标准动作
- 16 个顺时针注视方向
- 修正后的 jumping 动作与其他动作大小一致
- 透明 WebP 图集，无色键残留

## 安装

下载最新 Release 中的 `deepseek-drool-v1.0.0.zip`，解压后将 `deepseek-drool` 文件夹复制到：

```text
%USERPROFILE%\.codex\pets\deepseek-drool
```

最终目录应为：

```text
%USERPROFILE%\.codex\pets\deepseek-drool\
├─ pet.json
└─ spritesheet.webp
```

重新打开 Codex Desktop，然后在宠物选择中启用“流口水 DeepSeek 酱”。

## 手动安装

也可以克隆本仓库并复制文件：

```powershell
$target = Join-Path $env:USERPROFILE '.codex\pets\deepseek-drool'
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item .\pet.json, .\spritesheet.webp -Destination $target -Force
```

## 图集说明

- 单格：`192 × 208`
- 布局：`8 × 11`
- `spriteVersionNumber`: `2`
- 标准动作：idle、running-right、running-left、waving、jumping、failed、waiting、running、review
- 方向动作：000° 到 337.5°，每次递增 22.5°

![16 向检查](preview/look-directions.png)

## 许可证

- 配置、文档及仓库辅助内容： [MIT](LICENSE)
- `spritesheet.webp` 与 `preview/` 中的原创视觉贡献： [CC BY 4.0](LICENSE-ASSETS)

许可证只覆盖项目作者有权许可的部分，不包含第三方名称、商标、标志或其他第三方权利。详情见 [NOTICE.md](NOTICE.md)。

## 非官方声明

本项目是非官方同人作品，与 DeepSeek 无隶属、赞助或认可关系。DeepSeek 及相关名称、标志和商标归其各自权利人所有。
