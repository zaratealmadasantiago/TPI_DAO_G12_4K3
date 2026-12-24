# TPI_DAO_G12_4K3

Aplicación web full-stack desarrollada como Trabajo Práctico Integrador.

## 📋 Requisitos previos
- **Python 3.10+**
- **Node.js 18+** y `npm`

---

## 🚀 Instalación y ejecución

### 1. Backend (`/backend`)
Desde una terminal, ubicarse en la carpeta `backend`:

```bash
cd backend
```

Instalar las dependencias desde `requirements.txt`:
```bash
pip install -r requirements.txt
```

Inicializar la base de datos ejecutando el script `seed`:
```bash
python seed.py
```

Levantar el servidor backend:
```bash
python main.py
```

El servidor backend quedará corriendo en el puerto **`3000`** (`http://localhost:3000`).

---

### 2. Frontend (`/frontend`)
En otra terminal, ubicarse en la carpeta `frontend`:

```bash
cd frontend
```

Instalar las dependencias con `npm`:
```bash
npm install
```

Iniciar el servidor de desarrollo:
```bash
npm run dev
```

Una vez iniciado, abrí la URL local que muestre la terminal (generalmente `http://localhost:5173`).
````[cite: 8]
